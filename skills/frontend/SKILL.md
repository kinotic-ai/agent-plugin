---
name: frontend
description: >
  How a frontend or Node client talks to a Kinotic application: how the UI resolves which
  server URL to connect to, how to verify a UI on its published site, Kinotic.connect, the three VITE_KINOTIC_* build variables
  the deployment sets, browser sign-in through the gateway's login routes and the session
  cookie it establishes, BasicCredentialsResolver and BearerCredentialsResolver for Bun
  and Node clients, machine identities via environment credentials, OIDC login, sign-up pages and
  application users through ApplicationLogin of @kinotic-ai/app-api and Kinotic.session of
  @kinotic-ai/core, invoking published services and entity repositories from the UI, and
  the vite.config.ts a UI needs to bundle the domain package and its entity decorators. Use when building a
  Kinotic app frontend or SPA, working out what host or URL the UI should point at, wiring
  up login or authentication, sending a user whose session ended back to sign-in,
  connecting any client to a Kinotic server, or when a UI bundle fails to load with a
  SyntaxError or a blank page.
---

# Frontends and Clients

**Before anything else**, once per session, check for a newer version of this plugin and offer the user the update, as `references/plugin-version.md` in the `create-app` skill says. When the project you are working in was last brought up to an older plugin version, offer the user the upgrades it is missing, as that file says. Whenever you change a Kinotic project's files, stamp the plugin version into its `.config/agent-plugin.json` as that file says.

Every client — browser SPA, Node client, script — speaks the same STOMP-over-WebSocket
protocol to the Kinotic RPC gateway. There is no REST layer for application services;
the only REST endpoints are platform auth and OAuth (`/api/auth/*`), MCP (`/mcp`) and
`/health`. Frontends
live in `packages/ui` of the project scaffold and may use any framework that builds to
static assets. Docs: <https://kinotic.ai/apps/security/authentication>.

A UI under `packages/ui` **is** built and published by the deployment and served at its own
site — see "The UI build contract" below for what the build is handed and what it must
produce.

Authentication happens at the **WebSocket upgrade**, and every authentication carries a
scope. Application users always authenticate at APPLICATION scope — both
`organizationId` and `applicationId` are supplied (directly or via JWT claims). Scope
isolation means a user of one application can never reach another application, even
with the same identity provider.

An application-scope connection may **call** services in its own
`app.<org>.<app>` zone and use entity repositories (`app-api`), which is everything a
frontend needs. It cannot **host** a `@Publish` service — that requires organization
scope, and is what the deployment's runtime does (see the `services` and `deploying`
skills).

`Kinotic.connect(options?)` takes an optional plain `ConnectOptions` literal; every
field is optional. Unset server fields resolve in order: explicit value →
`KINOTIC_SERVER_HOST` / `KINOTIC_SERVER_PORT` / `KINOTIC_SERVER_USE_SSL` → the browser's
own location → `https://api.kinotic.ai`. Credentials resolve through a resolver chain:
the environment variables, then the browser session.

## How the UI knows where the server is

Answer this before writing any connect code — it decides what the connect code passes, and
it is the question the resolution ladder above does not settle on its own.

**The environment-variable rung does not exist in a browser.** Core takes those variables
from the Node or Bun process it runs in, and a page in a browser has no such process (Vite
exposes the build's variables on `import.meta.env` instead). So setting
`KINOTIC_SERVER_HOST` for a UI's build does nothing for an SPA — the ladder skips straight
from an explicit `server` option to `window.location`, which for a published UI is its own
site, not Kinotic. So the UI passes `server` explicitly.

A published UI is served from its own site host, and the deployment sets `VITE_KINOTIC_HOST`,
`VITE_KINOTIC_PORT` and `VITE_KINOTIC_USE_SSL` for the build to the application's API host on
the server it deploys to. `serverFromEnv(import.meta.env)` of `@kinotic-ai/app-api` builds the
`server` from those variables, and `ApplicationLogin` of the same package sends the sign-in
requests to it with `credentials: 'include'`, so the session cookie travels, and opens the
connection on it (Recipe 1). Nothing is hand-set, and the code is the same on every server.

The session cookie is `SameSite=Lax`, which is sent whenever the API and the site share a
site, as an application's API host and its sites do: both under `kinotic.io` on Kinotic Cloud
(the API host `<organizationId>--<applicationId>.apps-api.<zone>`, the sites
`<applicationId>--<uiName>.<organizationId>.<zone>`; `kinotic.ai` holds only the platform's
own hosts), and both under `kinotic.localhost` on a local Kinotic. A published UI therefore
uses the cookie flow (Recipe 1).

## The UI build contract

Every UI package under `packages/ui` that declares a `build` script is built during the
deployment with `bun run build` and published to its own site. The build is handed its
application's API host, `<organizationId>--<applicationId>` under the platform's application
API domain, as exactly three variables, and Vite exposes them to the page on its own:

| Variable | Value | What the UI does with it |
|---|---|---|
| `VITE_KINOTIC_HOST` | e.g. `acme--orders.apps-api.kinotic.io` | The host the UI connects to Kinotic on from the browser |
| `VITE_KINOTIC_PORT` | e.g. `443` | Its port |
| `VITE_KINOTIC_USE_SSL` | `true` or `false` | Whether to connect over TLS |

Publishing needs **no `vite.config.ts` changes** — no `base`, no `define`. A UI on another
build tool must pass the three through to the page itself. A UI that imports the domain package
does need a domain alias and a decorator plugin in its Vite config; see below. The
deployment hands the build no base path and no commit, and the publish uploads `dist` under
the site's root as it is.

The UI does not read the three itself. It hands `import.meta.env` to `serverFromEnv` of
`@kinotic-ai/app-api` (Recipe 1), which returns the server to connect to, defaults the port to
the scheme's, and throws when `VITE_KINOTIC_HOST` is unset or `VITE_KINOTIC_PORT` is not a port. It needs no declaration of the
variables in a `vite-env.d.ts`.

Files under `assets/` carry Vite's content hash in their name and are cached for a year;
everything else, `index.html` included, is never cached. A file outside `assets/` that
changes between publishes is therefore safe.

Each site publishes `version.json` (`{ "commitSha": "<commit>" }`) next to `index.html`.
The platform reads it to decide when a site is ready. A publish deletes the previous
commit's files.

A build that leaves no `dist/index.html` **fails the deployment**, naming the UI — so a UI
whose build writes elsewhere never publishes.

A package under `packages/ui` **without** a `build` script is treated as a library and is
never published — that is how shared component packages live there.

Kinotic projects run on Bun, whose built-in WebSocket accepts the upgrade headers
credentials travel on. Only a **Node** process sending credentials must first call
`ensureNodeWebSocket()` from `@kinotic-ai/core/node`, which swaps in `ws` because Node's
own WebSocket ignores a headers option. It is a no-op under Bun and unnecessary in the
browser — do not add it to a Bun entry point.

## Verifying a UI

A UI is tried on its published site, never on a dev server or a proxy in front of Kinotic: the
deployment builds it with the variables for the server it deploys to, so the site is the only
place it runs as its users see it. After changing a UI, commit and push (`deploying` skill),
then:

1. Call `Project Service Find Deployment` with `{"projectId": "<project id>"}` until
   `state.observed.phase` is `RUNNING` with `state.observed.commitSha` at the pushed commit,
   or `FAILED`, whose `failureMessage` says why.
2. Call `Ui Deployment Service Find All For Project` with `{"projectId": "<project id>"}`. Each
   UI deployment carries the site's `url`
   (`https://<applicationId>--<uiName>.<organizationId>.<sites domain>`), its `state`
   (`observed.phase` `PROVISIONING` until the site serves the commit, then `READY`), and an
   `observation` saying what the site answered while it does not yet serve the commit.
3. Fetch `<url>/version.json`; the site serves the push once its `commitSha` is the pushed
   commit.
4. Give the user the `url` to open, and say what to try there: signing up, signing in, the
   screens the change touched.

Kinotic OS MCP tool names are opaque hashes; pick the tool whose description starts with the
title. A local Kinotic serves its sites over plain `http`, and the session cookie is `Secure`
(a `__Host-` cookie), so signing in there relies on the browser treating `*.localhost` as a
secure context: Chrome and Firefox do, Safari does not store the cookie.

## Using the domain package in a Vite UI

A UI that imports the domain package (`@<project slug>/domain`, for its repositories or entity
types) needs two things in its `vite.config.ts`:

- **An alias to the domain package's source.** The deployment runs `bun run build` in the UI's
  own directory and never builds the domain package. A production Vite build resolves the
  package to its `dist/index.js`, which does not exist, and fails with `failed to resolve
  import "@<project slug>/domain"`. Aliasing the package to its `index.ts` bundles the source.
- **A plugin that compiles the decorators**, when the UI uses an entity class as a value. The
  persistence decorators (`@Entity`, `@Id`, `@TenantId`, `@Query`, …) are standard TC39
  decorators, and Vite 8 copies them into the bundle unchanged. No browser parses that
  syntax, so the bundle fails to load and the page stays blank.

The decorators reach the bundle only when the UI uses an entity class as a value: `new Todo()`,
`instanceof Todo`, or reading a static off the class. The template's domain package declares
`"sideEffects": false`, so a UI that imports a repository and uses `Todo` only as a type
(`import { TodoRepository, type Todo } from '@<project slug>/domain'`) has the entity module
dropped from its bundle. A project created before the template declared it lacks the field;
add it to `packages/domain/package.json`. When unsure which case a UI is in, add the plugin.

The plugin is `kinoticDecorators()`, exported from `@kinotic-ai/persistence/vite`. Import it;
never write a copy of it into the UI. Add `"@kinotic-ai/persistence": "catalog:"` and
`typescript` to the UI's `devDependencies`. For a UI at `packages/ui/<name>`:

```typescript
// vite.config.ts
import { fileURLToPath } from 'node:url'
import { kinoticDecorators } from '@kinotic-ai/persistence/vite'
import { defineConfig } from 'vite'

export default defineConfig({
    // Compiles the TC39 decorators on entity and repository classes, which Vite leaves in the bundle
    plugins: [kinoticDecorators()],
    resolve: {
        // The deployment builds this UI without building the domain package, so bundle its source
        alias: {
            '@<project slug>/domain': fileURLToPath(new URL('../../domain/index.ts', import.meta.url))
        }
    }
})
```

The plugin compiles every `.ts` module outside `node_modules` that imports from
`@kinotic-ai/persistence` (the entities and repositories) and leaves the rest of the UI to
Vite; add a framework plugin such as `vue()` after it. Verify the build with `bun run build`
in the UI's directory, then parse the bundle, for example `node --check` on each file in
`dist/assets/*.js`; searching the bundle for `@Entity` misses minified output. A syntax
error in a module the plugin compiles fails the build, naming the file and line. A project
whose `vite.config.ts` still carries its own `kinoticDecorators` function predates the
export; the 0.7.11 entry of `references/upgrades.md` in the `create-app` skill replaces it.

## Recipe 1 — Browser SPA (session cookie)

A browser **cannot** set WebSocket upgrade headers. `BasicCredentialsResolver` puts the
credentials in upgrade headers, which only the Node and Bun sockets accept, so in a browser
the connection never authenticates (`Credential resolution failed`, or with
`maxConnectionAttempts` set, `Max number of reconnection attempts reached`). In a browser
the session cookie is the credential, and the gateway's login route establishes it.

- The app server identifies the application from the request's hostname, the API host the
  UI connects to (`<organizationId>--<applicationId>.<apps API domain>`), so the login routes
  carry no organization or application id in their path.
- The app-scope password login is `POST /api/auth/app/login` with `{ email, password }`. It
  answers `204` and sets the cookie, `401` with `{ "error": "Invalid credentials" }` for a
  wrong email or password, `400` for a blank field, or `403` when the page that sent it is
  not one of the application's UIs (its published sites, plus any origin matching the app
  server's `kinotic.appServer.localUiOriginPattern`, which a local Kinotic sets to
  `http://localhost:<any port>`; Kinotic Cloud sets none). This origin permission alone
  does not make direct localhost-to-`kinotic.localhost` cookie authentication work: those
  hosts are cross-site and the default `SameSite=Lax` cookie is withheld on cross-site
  fetches, even with `credentials: 'include'`. For a deliberately cross-site local setup,
  the operator must configure `kinotic.apiGateway.sessionCookieSameSite: NONE` on the app
  server and the browser must permit third-party cookies; the cookie remains Secure, so
  its transport must also be accepted by the browser. Do not change production defaults
  for a local UI. Verify the complete login/session/WebSocket flow in a browser, or use
  the published local site, whose host shares the API's site.
  The user must exist in **that application's** user base (portal, Application →
  **Users**); the route does not authenticate organization members.
- `GET /api/auth/me` answers `204` when the browser holds a live session and `401`
  otherwise. `POST /api/auth/logout` ends the session.
- Every request carries `credentials: 'include'`, and the connection takes only the
  server: the STOMP upgrade rides the cookie.

The UI writes none of those requests. `ApplicationLogin` of `@kinotic-ai/app-api` is the
client of the app server's sign-in and sign-up routes, and `Kinotic.session` of
`@kinotic-ai/core` owns the session: it is the only code that calls `/api/auth/me` and
`/api/auth/logout`. Add both packages to the UI's `dependencies` as `"catalog:"` (the
project's root `package.json` pins them), and make the one object every page uses:

```ts
// src/kinotic/login.ts
import { ApplicationLogin, serverFromEnv } from '@kinotic-ai/app-api'

/** The application's login at the API host the deployment built this UI against. */
export const appLogin = new ApplicationLogin(serverFromEnv(import.meta.env))
```

| The UI | Calls | What it does |
|---|---|---|
| Starts, or returns to an open tab | `await appLogin.resume()` | Opens the connection on the session cookie. Rejects when the user is not signed in, so the UI shows the login page |
| Submits the login form | `await appLogin.login(email, password)` | Signs in, then opens the connection. Rejects with the server's message; when it gives none, `Invalid credentials` for a refused login and `Could not sign in` otherwise |
| Signs out | `await Kinotic.session.logout()` | Ends the session on the server, then closes the connection. Always resolves |
| Shows who is signed in | `Kinotic.session.connectedInfo?.participant` | The participant of the open connection, `null` while there is none |

`resume()` and `login()` resolve with the connection's `ConnectedInfo`. Both make at most
three attempts to connect, so a gateway that cannot be reached fails the sign-in instead of
leaving the login button waiting. The same bound applies when an open connection drops:
after three failed reconnects it ends for good and `Kinotic.session.ended` reports
`CONNECTION_LOST` (below). Calls to `resume()`, `login()` and `logout()` run one at a time,
in the order made, so a double click never opens two connections.

Never write `fetch` calls to `/api/auth/*`, a `serverOptions()` or `apiUrl()` helper, or a
`resume()` / `logout()` of the UI's own: those are the copies the packages replace. A
project that still has them in a `src/kinotic/session.ts` predates the packages; the
0.7.11 entry of `references/upgrades.md` in the `create-app` skill says how to replace
them, call by call.

### When the session ends

The gateway closes a connection opened with the session cookie as soon as its session ends:
the session expires, or the user signs out in another tab, or the user is disabled. When the
session expires depends on the connection's `sessionKeepAlive` option. In the default
`ACTIVITY` mode, which `appLogin.resume()` and `appLogin.login()` use, the session expires once it has gone unused
for `kinotic.apiGateway.sessionTimeout` (30 minutes by default). Use means a request or a
message sent to the gateway from any tab on the session, so tabs of one UI stay signed in
together and are signed out together. The page does not have to send anything for this to
happen, so the connection of a tab left idle closes while it sits open, and every call made
after that fails. In `CONNECTION` mode an open connection keeps the session alive on its
own, so only a sign-out or a disabled user ends it; in `NONE` mode a connection keeps no
session alive.

`Kinotic.session.ended` reports that end. Subscribe once at startup and send the user back
to the sign-in page. It emits once per session that ended without the page asking, after
asking the gateway which end it was: `SIGNED_OUT` when the user was signed out, which
deserves a neutral notice ("You were signed out"), not an error, and `CONNECTION_LOST` when
the connection ended for good while the session lives, or the gateway gave no answer within
a few seconds. A connection the client is reconnecting on its own, and one the page closed
with `Kinotic.session.logout()`, emit nothing.

```ts
// src/main.ts, once, before the first resume()
import { Kinotic, SessionEndType } from '@kinotic-ai/core'

Kinotic.session.ended.subscribe(({ type, cause }) => {
    if (type === SessionEndType.SIGNED_OUT) {
        router.push({ path: '/login', query: { signedOut: '1' } })
    } else {
        console.warn('The connection was lost', cause)
        router.push('/login')
    }
})
```

The login page shows the notice when `signedOut` is set; after signing in again,
`appLogin.login()` opens a fresh connection. Never subscribe to
`Kinotic.eventBus.connectionEnded` to detect this, or ask `/api/auth/me` from the UI: that is
what `ended` does.

One condition applies only to a **self-hosted** server; on Kinotic Cloud it is already
settled. The cookie is `SameSite=Lax`, sent when the API and the site share a site — which
the hosted platform does. A self-hosted environment whose API sits on a different site from
its published UIs (a tunnel origin such as ngrok, say) needs
`kinotic.apiGateway.sessionCookieSameSite: NONE` in the server's profile, which sends the
cookie from any origin the CORS pattern admits.

## Recipe 2 — Machine identity, zero ceremony (environment credentials)

The default credential resolver chain takes a machine identity from two variables of the
process it runs in, `KINOTIC_CLIENT_ID` (the machine's id) and `KINOTIC_CLIENT_SECRET` (its
secret). The user sets both where the script runs; a script or local process then passes
nothing:

```typescript
import { Kinotic } from '@kinotic-ai/core'

await Kinotic.connect()
```

Create the machine in the portal: **Application → Machines → create machine**. The
secret is disclosed exactly once (only a hash is stored), so it can be rotated but never
re-read. Machines created there are **application scope** — they call services and use
repositories, and cannot publish a service. Optionally `KINOTIC_ORGANIZATION_ID` /
`KINOTIC_APPLICATION_ID` pin the scope explicitly; `KINOTIC_TOKEN` resolves to bearer
auth instead. A `clientId` containing `@` is a user email; anything else resolves only
to a machine identity. When nothing resolves, connect fails with
`No Kinotic credentials found; consulted: <resolvers>`.

Do not borrow a project deployment's machine secret for this — rotating it cuts the
running deployment off.

## Recipe 3 — explicit credentials in code

For **Bun and Node clients** — scripts, tests, machines. Both resolvers below put the
credentials in WebSocket upgrade headers, which a browser cannot send; a browser signs in
through Recipe 1.

Email/password (an application user):

```typescript
import { BasicCredentialsResolver, Kinotic } from '@kinotic-ai/core'

await Kinotic.connect({
    credentials: new BasicCredentialsResolver('user@example.com', 'password', 'my-organization', 'my-application')
})
```

The arguments are `(clientId, clientSecret, organizationId?, applicationId?)` — scope
is structural: neither id → SYSTEM, organization only → ORGANIZATION, both →
APPLICATION. (In Node, call `ensureNodeWebSocket()` first; on Bun, don't.)

Bearer token (OIDC):

```typescript
import { BearerCredentialsResolver, Kinotic } from '@kinotic-ai/core'

await Kinotic.connect({ credentials: new BearerCredentialsResolver(async () => await getToken()) })
```

The supplier runs before every (re)connect, so short-lived tokens refresh
automatically. A Kinotic-minted JWT already carries the organization/application
claims — no extra scope headers.

## Application users, sign-up and OIDC login

An application's users are its own user base, apart from the organization's members, and
an identity at a provider never grants access by itself. A user comes from one of:

- **An invitation.** An organization admin invites the email from the portal's
  Application → **Users** page; the invitee accepts the emailed link with a password and
  from then on signs in through Recipe 1's `appLogin.login()`.
- **Sign-up with an email and a password.** While the application's **Email and
  password** provider has `createUserOnSignIn` on, and only while the application's
  `tenantManagement` is `SYSTEM`, a new person signs up on the UI's `/signup` page
  (below), which gives them a tenant of their own.
- **First sign-in through a provider.** An `ApplicationOidcConfiguration` with
  `createUserOnSignIn` on turns an identity it verifies that no user is bound to into a
  user, from the provider's verified email and name — only while the application's
  `tenantManagement` is `SYSTEM` (the default is `TENANT_ADMINISTRATORS`), which gives
  each such user a tenant of its own. A `TenantOidcConfiguration` with
  `createUserOnSignIn` does the same into its tenant, at that tenant's login.

A Google or Microsoft provider may use Kinotic's own registration with the provider
(`clientRegistrationType` `MANAGED`, no client of the organization's own) or the
organization's (`OWN`); sign-in and sign-up behave the same either way. An identity with
no user and nothing to create one ends at `no_user`; one whose email the application
already holds under another method ends at `user_exists`; a Microsoft account whose email
the token does not vouch for ends at `email_not_verified`.

The login page offers every method at once — the password form (Recipe 1's
`appLogin.login()`) and a "Continue with <name>" button per provider — and never asks the
server about an email first; there is no lookup route.

1. To see what the login offers, call the MCP tool whose description begins with
   `Application Service Get Login Methods`, with `{"applicationId": "..."}` (Kinotic
   MCP tool names are opaque hashes; match on the description). It answers
   `[{configurationId, type, name, provider, signUp}]` in presentation order. A `PASSWORD`
   entry is the email and password form; an `OIDC` entry is a provider button. `signUp`
   true means new people may sign up through it. A list with no `OIDC` entry means the
   login is password only — tell the user rather than writing provider buttons nobody can
   use.
2. At runtime the page reads the same list with `await appLogin.loginMethods()`, which
   answers `LoginMethod[]`, `{ configurationId, type, name, provider, signUp }` in the order
   to show them:
   - `type` is `LoginMethodType.PASSWORD` for the email and password form, or
     `LoginMethodType.OIDC` for a provider button. `provider` is the kind's key (`google`,
     `azure-ad`, `okta`, …) for branding, `null` for `PASSWORD`.
   - A button calls `await appLogin.continueWith(method)`, and the browser leaves the page
     for the provider. It rejects with the server's message for a configuration the login
     does not offer, or from a page that is not one of the application's UIs.
   - The provider returns to the API host (a shared registration via the app server's
     shared host), which sets the session cookie and sends the browser to `/` on the site
     that started the sign-in. The UI's startup `appLogin.resume()` then finds the live
     session and opens the connection.
   - A failed sign-in lands on `<site>/login?error=<code>` (`no_user`, `user_disabled`,
     `user_exists`, `email_not_verified`, `handoff_invalid`, `state_mismatch`,
     `exchange_failed`, …; `no_user` and `email_not_verified` add `&provider=<key>` naming
     the provider that verified the identity), so the UI needs a `/login` route that shows
     the error and the methods again. One whose flow session is lost lands on the
     application's primary UI's `/login` instead.

   ```ts
   import { LoginMethodType, type LoginMethod } from '@kinotic-ai/app-api'
   import { appLogin } from './kinotic/login'

   const methods: LoginMethod[] = await appLogin.loginMethods()
   const passwordMethod = methods.find(method => method.type === LoginMethodType.PASSWORD)   // show the form when present
   const providers = methods.filter(method => method.type === LoginMethodType.OIDC)          // one button each
   // a provider's button: await appLogin.continueWith(method)
   ```
3. A page served at one of a tenant's sites signs in to that tenant with the same calls:
   the list adds the tenant's own providers ahead of the application's, and the login admits
   only the tenant's users. A page that is not a tenant site (a UI on localhost, say) names
   the tenant when it makes the login, `new ApplicationLogin(serverFromEnv(import.meta.env), tenantId)`;
   the calls reject for a tenant the application lacks. The MCP tool lists the application's
   own login only.

### Sign-up with an email and a password

While the `PASSWORD` entry's `signUp` is true, the UI serves a `/signup` page and the
`/signup/verify` page the link opens; a tenant's site signs no one up.

- `/signup` calls `await appLogin.startSignUp(email)`. The answer depends on whether the
  server sends email, and the page must handle both, since the same app runs on every
  server:
  - `{ type: SignUpStartedType.EMAILED }` — the link was emailed. Tell the person to check
    their inbox. The server answers this for every email, including one that already has a
    user, so it reveals nothing.
  - `{ type: SignUpStartedType.LINK, verificationUrl }` — the server sends no email (a local
    server does not), so show the link on the page for the person to open. Never tell them
    to check their inbox here: nothing was sent.
  - It rejects with `An account already exists for this email. Sign in instead.` when the
    server sends no email and the email already has a user; offer sign-in.

  Returning the link is intended, not a hole for the app to close. A Kinotic server sends
  no email only when its operator turned email off (`kinotic.domain.email.enabled: false`),
  as the local Kinotic `kinotic local up` starts on the developer's own machine does so they
  can try their app without an email service; only the developer can reach it, so handing
  them the link exposes nothing. A server that sends email, Kinotic Cloud included, never
  puts the link in a response. The server decides which answer to give, so the page shows
  whatever it receives: never hide the link, check which server it runs on, or treat the
  link as a misconfiguration.
- `/signup/verify?token=…` asks for a password and an optional name (at most 200
  characters) and calls `await appLogin.completeSignUp(token, password, displayName)`, which
  creates the user, signs the page in and opens the connection. It rejects with the
  server's message for a token that is unknown, used or expired, and when the email already
  has a user, who signs in. It resolves with the connection's `ConnectedInfo`, or with
  `null` when the account was created but the connection could not be opened. Completing the
  sign-up creates the account and spends the link, so on `null` send the person to the login
  page to sign in with their new password, with a notice that the account exists, instead of
  leaving them on a page whose link no longer works.

```ts
import { SignUpStartedType } from '@kinotic-ai/app-api'
import { appLogin } from './kinotic/login'

// /signup
const started = await appLogin.startSignUp(email)
if (started.type === SignUpStartedType.LINK) {
    showLink(started.verificationUrl)        // nothing was emailed: the person opens this link
} else {
    showCheckYourInbox()
}

// /signup/verify?token=…
const token = new URLSearchParams(window.location.search).get('token')!
const connected = await appLogin.completeSignUp(token, password, displayName)
router.push(connected ? '/' : { path: '/login', query: { created: '1' } })
```

## Calling services from the frontend

Once connected, the frontend calls published services exactly like any client — the
hand-written proxy pattern from the services skill (note the `~` between zone and
qualified name):

```typescript
const proxy = Kinotic.serviceProxy('app.my-organization.my-application~com.example.OrderService')
const orders = await proxy.invoke('findOpenOrders', [customerId])
proxy.invokeStream('watchOrder', [orderId]).subscribe(update => render(update))
```

A proxy call reaches a service only while that service is running — which, for an
application's own services, means the project has been deployed. If calls fail to
resolve, check the deployment before debugging the address (`deploying` skill).

Generated entity repositories (entities-and-persistence skill) also work in the
browser after `Kinotic.use(PersistencePlugin)` — data access needs no bespoke backend
endpoints.

## Further reading

- Authentication: <https://kinotic.ai/apps/security/authentication>
- Service proxies: <https://kinotic.ai/apps/services/service-proxies>
- Platform auth model: <https://kinotic.ai/platform/system-security>
