# Project upgrades

What each plugin version changed in how a Kinotic project is built, and how to bring an
existing project up to it. `references/plugin-version.md` says when these entries are
considered and how the user is asked; this file is only the entries.

Each entry has the plugin version that introduced it, and:

- **Changes**: what the user is told the upgrade does to their project.
- **Detect**: how to tell that a project still needs the upgrade. An entry applies when any
  of its checks finds something.
- **Steps**: what to change, in order.
- **Verify**: what must hold before the project is stamped.

Every entry is written for the current `@kinotic-ai/*` packages, so its first step is always the
same: bring the project's packages up to date, as `references/package-updates.md` says. A
change that needs nothing but newer packages has no entry; the regular update brings it.

Add an entry in the same change as the skill change that makes existing projects differ
from new ones, under the plugin version that change is released as. Newest first.

## 0.7.27 — A service works in the caller's tenant or in the application

**Changes.** A service's `parent` alone decides where its caller needs a role. One with `parent: 'tenant'`
works in the caller's own tenant: a function of it that takes a `tenantId` parameter fails the next deployment, and
keeps a microservice already deployed with one from starting again if it restarts first, so do this entry promptly; and
a call carrying an object of another tenant is refused. One with `parent: 'application'` needs a role on the whole
application, as the rows of a `NONE` entity need one on the application or on that entity. A role on one tenant no
longer reaches either.

**Detect.** Any of:

- A function with a parameter that holds a tenant, `tenantId` or any other name, in a class with `@AuthzResource`
  that names `parent: 'tenant'` or a type inside it.
- A class with `@AuthzResource` that names `parent: 'application'`, no `parent`, or another type of the
  project that is not inside `'tenant'`.
- An entity with `MultiTenancyType.NONE`, which is also what `@Entity()` without one means.

**Steps.**

1. **Packages.** Bring them up to date, as `references/package-updates.md` says.
2. **Each function that takes a tenant.** Ask who calls it. If only for the caller's own tenant, remove the
   parameter and take the tenant from the participant. If for any tenant, by support staff or by another
   microservice, move it to a service of its own type with `parent: 'application'`, and change its callers. There, a
   check that refused callers carrying an `applicationId` is no longer needed.
3. **Each class found.** Ask whether its callers work in their own tenant. If so, declare
   `parent: 'tenant'`; if not, `parent: 'application'`.
4. **Roles.** Tell the user which services and `NONE` entities belong to the whole application, and that
   whoever holds their role on a tenant alone needs it on the application, or for an entity on that
   entity. Name any service that reaches every tenant, whose role only support staff should hold. They grant roles in
   the portal; no MCP tool does. Roles granted on the application keep working.

**Verify.**

1. `bun run generate --requireAuthz` and `bun run type-check` pass.
2. Once deployed, every microservice's deployment is running and its log holds no registration error.

The checks under **Detect** still find the classes and entities that belong to the application: they are
done once step 4 has been told to the user.

## 0.7.26 — Every published service declares who may call it

**Changes.** Each service of the project says which permission a caller needs, and Kinotic
refuses a caller that does not hold it. A project with a service that does not say so fails
its next deployment. Once a service is checked, the application's users are refused its
functions until the user grants them a role in the portal. Helper methods that callers could
reach by mistake are closed to them.

**Detect.** Any of, in a project with `@Publish` classes:

- `.config/kinotic.config.ts` names no `servicesPaths`, or none that holds one of the classes.
- The entry point of a microservice under `packages/microservices` does not import the generated
  `ServiceDefinitions.ts`.
- A class has neither `@AuthzResource` nor `@AuthzUnchecked`.
- A class, or one it extends, has a method marked `private` or `protected`, whatever the method's
  name and whatever the class declares.
- A class has `@AuthzResource` with no `permission`, and one of its functions has no
  `@AuthzUnchecked`, no `@AuthzCheck` that names a `permission`, and a name whose first word is not
  one the `services` skill derives a permission from. An `@AuthzCheck` that names only a
  `resourceId` or a `resourceType` gives no permission.
- A class has `@AuthzResource` with no `parent`, or with a `resourceType` the `services` skill says
  not to use.

**Steps.**

1. **Packages.** Bring them up to date, as `references/package-updates.md` says.
2. **Each `private` or `protected` method found.** Make it an ES private method (`#total()`), or
   move it out of the class when a subclass uses it or it carries a decorator. Do this before
   declaring anything: with a name such as `findAllForTenant` the method would otherwise be given
   a permission of its own and served to everyone who holds it.
3. **Each class and function found.** Declare its authorization as the `services` skill's
   **Authorization — every service declares it** section says, with a parent on every
   `@AuthzResource` that names none: `'tenant'`, or `'application'` for data all tenants share and for a
   service whose functions take a tenant. Before writing any, show the
   user the resource type and permissions you propose for each class, and every function you
   would leave open to all signed-in users with `@AuthzUnchecked`, and have them agree. A function
   the application's other microservices call needs no `@AuthzUnchecked`: they are served it anyway.
   Keep every check a function already makes on its caller.
4. **The definitions.** Name every directory holding `@Publish` classes in `servicesPaths`. Set
   `generatedPath` to `'generated'` unless the config already names one. Import the generated module
   first in the entry point of each microservice under `packages/microservices`,
   as that skill's **Parameter and return types** section says. A service with a declaration
   and no definition refuses to start. Leave the starter under `.config/templates/microservice` as
   it is: it publishes nothing. Until `servicesPaths` is set, `generate --requireAuthz` fails,
   or passes without checking a service on a CLI older than this release's.
5. **Roles.** Tell the user which roles the project's services now have, and that they grant
   them in the portal right after the deployment, or its users, and any machine that calls the
   services from outside, are refused with `Not authorized`. The application's own microservices
   need no role.

**Verify.**

1. `bun run generate --requireAuthz` passes, and the `ServiceDefinitions.ts` it writes names
   every `@Publish` class of the project.
2. `bun run type-check` passes.
3. None of the checks under **Detect** finds anything. The first two commands do not catch a
   missing `parent`, a `resourceType` that cannot be used, or a helper whose name derives a
   permission.

The server checks the declarations again when a microservice starts, and refuses one it cannot use.
Once the upgrade is pushed and deployed (the `deploying` skill), check that every microservice's
deployment is running and that its log holds no registration error.

## 0.7.25 — A Node process needs no WebSocket setup

**Changes.** A script or server running under Node connects without calling
`ensureNodeWebSocket()` first. The current packages no longer have that function, so a file
that still imports it fails to start.

**Detect.** A file outside `node_modules` names `ensureNodeWebSocket` or
`@kinotic-ai/core/node`.

**Steps.**

1. **Packages.** Bring them up to date, as `references/package-updates.md` says.
2. **Each file found.** Remove the import and the call. Nothing replaces them.

**Verify.**

1. `bun run type-check` passes.
2. No file of the project outside `node_modules` names `ensureNodeWebSocket` or
   `@kinotic-ai/core/node`.

## 0.7.18 — Sign-in and sign-up pages show every provider the application offers

**Changes.** The UI's sign-in and sign-up pages show the providers the application's login
offers each time they open, so a provider added in the portal appears in the app with no
change to the UI, and the sign-up page offers each provider that signs new people up
alongside the email and password form.

**Detect.** Any of, in the files of `packages/ui` outside `node_modules`:

- A UI calls `appLogin.login(` or `appLogin.continueWith(` and never `loginMethods(`.
- A UI writes a provider into a page: a configuration id, a hand-built `LoginMethod`
  object passed to `continueWith(`, or a list of methods that is not `loginMethods()`'s
  answer, such as one filtered by `provider` key or by `name`.
- A UI calls `loginMethods(` only once, at startup or in a module-level variable, and the
  `/login` page shows that list rather than asking again when it opens.
- A UI has a `/signup` page that calls `startSignUp(` and shows no button for the `OIDC`
  methods whose `signUp` is true.
- A UI has no `/signup` page while `Application Service Get Login Methods` lists a method
  whose `signUp` is true.

**Steps.**

1. Each `/login` page loads `await appLogin.loginMethods()` when it opens and renders it as
   the `frontend` skill's **Application users, sign-up and OIDC login** section says: the
   password form while a `PASSWORD` method is present, one "Sign in with <name>" button per
   `OIDC` method, calling `continueWith(method)` with the method from the list. Remove every
   provider written into the page; a brand icon per `provider` key stays, with a plain button
   for any other key.
2. Each `/signup` page does the same with the methods whose `signUp` is true, as that
   skill's **The sign-up page** says.
3. Call `Application Service Get Login Methods` with `{"applicationId": "<id>"}`. When it is empty, tell
   the user nobody can sign in at the application's own login yet (a tenant's site may still
   offer the tenant's own providers) and offer to set up sign-in, as the **Sign-in
   providers** section of the `create-app` skill says.

**Verify.**

1. `bun run type-check` passes, and in each UI's directory `bun run build` passes.
2. No file under `packages/ui` outside `node_modules` names a configuration id
   `Application Service Get Login Methods` answers.

Once the upgrade is pushed and deployed (the `deploying` skill), check the application's own
published site, not a tenant's: `/login` shows every method `Application Service Get Login
Methods` lists, and `/signup` every one whose `signUp` is true. A tenant's site shows its own
`loginMethods()` answer instead.

## 0.7.12 — `ApplicationLogin` finds the server itself and takes its settings as options

**Changes.** A UI no longer hands `ApplicationLogin` its server: `new ApplicationLogin()`
reads the application's API host the deployment gave the build, with Vite and Rsbuild
alike, so a UI may be built with either. The tenant to sign in to, and what
keeps the session alive, go in one options object, so a UI can choose a keep-alive mode.

**Detect.** Any of:

- A file imports `serverFromEnv` from `@kinotic-ai/app-api`.
- A file calls `new ApplicationLogin(` with an argument that is not an options object: a
  server, or a server and a tenant id.

A project that does not name `@kinotic-ai/app-api` at all needs the 0.7.11 entry first.

**Steps.**

1. **Packages.** Bring them up to date, as `references/package-updates.md` says.
2. **Each `new ApplicationLogin(…)`.** A server that came from `serverFromEnv(import.meta.env)`
   goes, since the login now reads it itself. A server the UI built by other means stays, as
   an option, and so does a tenant id:

   | The UI's code | Replace with |
   |---|---|
   | `new ApplicationLogin(serverFromEnv(import.meta.env))` | `new ApplicationLogin()` |
   | `new ApplicationLogin(serverFromEnv(import.meta.env), tenantId)` | `new ApplicationLogin({ tenantId })` |
   | `new ApplicationLogin(server)`, with a server the UI built by other means | `new ApplicationLogin({ server })` |
   | `new ApplicationLogin(server, tenantId)`, with such a server | `new ApplicationLogin({ server, tenantId })` |

3. **Each import of `serverFromEnv`.** Remove it; the package no longer exports it. A use of
   `serverFromEnv(import.meta.env)` other than as the login's argument becomes the three
   variables read where it stood. A port left out is 443 over HTTPS; the deployment always
   sets one:

   ```ts
   {
       host: import.meta.env.VITE_KINOTIC_HOST,
       port: Number(import.meta.env.VITE_KINOTIC_PORT) || undefined,
       useSSL: import.meta.env.VITE_KINOTIC_USE_SSL === 'true'
   }
   ```

**Verify.**

1. `bun install` passes, and `bun.lock` holds one version of each package:
   `grep -oE '"@kinotic-ai/[a-z-]+@[0-9][^"]*"' bun.lock | sort -u` prints each package once.
2. `bun run type-check` passes.
3. In each UI's directory, `bun run build` passes.
4. No file of the project outside `node_modules` names `serverFromEnv`.

## 0.7.11 — Sign-in, the session and the Vite plugin come from the packages

**Changes.** The project stops carrying code that the Kinotic packages now export: a UI's
own sign-in and session code is replaced by `ApplicationLogin` of `@kinotic-ai/app-api` and
`Kinotic.session` of `@kinotic-ai/core`, a UI's own `kinoticDecorators()` Vite plugin by the
one in `@kinotic-ai/persistence/vite`, and the project is built against
`@kinotic-ai/app-api` instead of `@kinotic-ai/management-api`.

**Detect.** Any of:

- The root `package.json` names `@kinotic-ai/management-api`, in `devDependencies` or
  `catalog`.
- A file imports `KinoticProjectConfig` or `appZone` from `@kinotic-ai/management-api`
  (`.config/kinotic.config.ts`, a microservice's `src/main.ts`, the starter microservice's
  under `.config/templates/microservice`).
- A UI under `packages/ui` has session code of its own: a file that calls `fetch` on a path
  under `/api/auth/`, or defines `serverOptions`, `apiUrl` or `watchSession` (usually
  `src/kinotic/session.ts`).
- A UI's `vite.config.ts` defines a `kinoticDecorators` function instead of importing it.

**Steps.**

1. **Packages, in the root `package.json`.** Bring them up to date, as
   `references/package-updates.md` says. Add `@kinotic-ai/app-api` to `catalog`, at the version
   that file says to add a package at, and `"@kinotic-ai/app-api": "catalog:"` to
   `devDependencies`. Remove
   `@kinotic-ai/management-api` from `devDependencies` and from `catalog`, unless a file of
   the project imports something else from it (search for `@kinotic-ai/management-api`
   once steps 2 and 3 are done). A microservice that imports participant guards such as
   `requireParticipant` can drop the import, but **keep the refusal each guard makes**. Read the
   caller from `context.participant`, as the `entities-and-persistence` skill describes, and throw
   `AuthorizationException` of `@kinotic-ai/core` where the guard would have:

   | The guard | Refuse when |
   |---|---|
   | `requireParticipant(p, isOrganizationParticipant)` | `!p \|\| !p.organizationId \|\| p.applicationId` |
   | `requireParticipant(p, isApplicationParticipant)` | `!p \|\| !p.applicationId` |

   If `management-api` stays, it is updated with the others, so the project resolves
   one version of every `@kinotic-ai` package.
2. **`.config/kinotic.config.ts`.** Import the type from the new package:
   `import type { KinoticProjectConfig } from '@kinotic-ai/app-api'`.
3. **Each microservice under `packages/microservices`, and the starter microservice at
   `.config/templates/microservice`** when the project has one, since the next microservice
   is copied from it. In `src/main.ts`, import `appZone` from `@kinotic-ai/app-api`. In its `package.json`, replace the
   `@kinotic-ai/management-api` dependency with `"@kinotic-ai/app-api": "catalog:"`, unless
   the microservice imports something else from `management-api`, in which case add
   `app-api` beside it.
4. **Each UI under `packages/ui` that has session code of its own.** Add
   `"@kinotic-ai/app-api": "catalog:"` and `"@kinotic-ai/core": "catalog:"` to its
   `dependencies`. Create `src/kinotic/login.ts` as Recipe 1 of the `frontend` skill shows,
   then replace every use of the old functions and delete the file that defined them:

   | The UI's own code | Replace with |
   |---|---|
   | `serverOptions()`, `apiUrl(path)` | Nothing: `appLogin` holds the server. Delete them |
   | `login(email, password)` | `appLogin.login(email, password)` |
   | `resume()`, which resolved `true` or `false` | `appLogin.resume()`, which rejects when the user is not signed in: `await appLogin.resume().then(() => true, () => false)` where a boolean is wanted |
   | `logout()` | `Kinotic.session.logout()` |
   | `watchSession(onSignedOut, onLost)` | `Kinotic.session.ended.subscribe(({ type, cause }) => …)`, calling what `onSignedOut` did for `SessionEndType.SIGNED_OUT` and what `onLost` did otherwise |
   | `loginMethods()`, `continueWith(method)` | `appLogin.loginMethods()`, `appLogin.continueWith(method)` |
   | The `LoginMethod` interface, `type: 'PASSWORD' \| 'OIDC'` | `LoginMethod` and `LoginMethodType` of `@kinotic-ai/app-api`; compare with `LoginMethodType.PASSWORD` and `LoginMethodType.OIDC` |
   | `startSignUp(email)`, read by `kind: 'emailed' \| 'link'` | `appLogin.startSignUp(email)`, read by `type`: `SignUpStartedType.EMAILED` or `SignUpStartedType.LINK` |
   | `completeSignUp(token, password, displayName)`, which sent the browser to `/login?created=1` itself when the connection failed | `appLogin.completeSignUp(…)`, which resolves `null` in that case: route to `/login?created=1` on `null`, and onward otherwise |
   | A `tenantId` passed to these calls | `new ApplicationLogin({ tenantId })`, once |

   Keep the UI's pages, routes and messages as they are; only the calls change. Remove the
   `VITE_KINOTIC_*` declarations from `src/vite-env.d.ts` only if no other file of the UI
   reads those variables.
5. **Each UI whose `vite.config.ts` defines `kinoticDecorators`.** Delete the function and
   the imports only it used (`typescript`, the `Plugin` type), and add
   `import { kinoticDecorators } from '@kinotic-ai/persistence/vite'`. Add
   `"@kinotic-ai/persistence": "catalog:"` to the UI's `devDependencies`, and keep
   `typescript` there. Leave the `resolve.alias` of the domain package as it is.

**Verify.** The first four before the project is stamped; the fifth once the upgrade is
deployed.

1. `bun install` passes, and `bun.lock` holds one version of each package:
   `grep -oE '"@kinotic-ai/[a-z-]+@[0-9][^"]*"' bun.lock | sort -u` prints each package
   once. The CLI depends on `@kinotic-ai/management-api`, so it stays in the lockfile; a
   second version of it there means a pin of the project's own was left behind.
2. `bun run type-check` passes.
3. In each UI's directory, `bun run build` passes and every file in `dist/assets/*.js`
   passes `node --check`.
4. No file of the project outside `node_modules` still matches a check under "Detect",
   other than a `management-api` pin that step 1 kept.
5. Once the upgrade is pushed and deployed (the `deploying` skill), try each UI on its
   published site as "Verifying a UI" in the `frontend` skill says: sign in, reload the
   page and stay signed in, sign out. If that fails, fix it in a further commit; the stamp
   stays.
