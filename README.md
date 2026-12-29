# Kinotic Agent Plugin

Build [Kinotic](https://kinotic.ai) applications with Claude Code, OpenAI's Codex, or xAI's
Grok Build. The plugin connects the coding agent to Kinotic OS through the platform's MCP
server and teaches it the Kinotic programming model, so a user can go from nothing to a
working application: sign up, create an Application and Project (Kinotic OS provisions the
Git repository), and develop entities, services, and frontends.

One repository serves every host from the same `skills/` and `commands/`; each host reads
its own manifest, which declares the `kinotic-os` MCP server:

| Host | Manifest |
|---|---|
| Claude Code, Claude desktop | `.claude-plugin/plugin.json` |
| Codex (CLI, IDE extension, ChatGPT desktop app) | `.codex-plugin/plugin.json` |
| Grok Build | `.grok-plugin/plugin.json` |

Grok Build's manifest also names the OAuth client it signs in with,
`https://kinotic.ai/oauth/grok-build-client.json`, because Grok Build has no client
metadata document of its own. The plugin has no root `plugin.json` or `.mcp.json`: Grok
Build would read a root `plugin.json` in place of its own manifest, and Claude Code loads
a root `.mcp.json` in addition to its manifest.

## Installation

**Claude Code**

```
/plugin marketplace add kinotic-ai/agent-plugin
/plugin install kinotic@kinotic
```

**Claude desktop app**

Work in a local session in the Code tab. Add the marketplace with the
`/plugin marketplace add` command above in a Claude Code terminal session, then install
the plugin with `/plugin install` there or with the Code tab's **+** button →
**Add plugins** → `kinotic`, at user scope either way: the terminal and the desktop app's
local sessions read the same user settings. The session's folder need not be a git
repository, so a new user starts in any empty folder and runs `/kinotic:new-app`, which
clones the provisioned project repository into a subfolder of it; later sessions open on
that clone. Leave worktree isolation off for that first session, since it requires a git
folder.

A plugin installed with `/plugin` stays on that computer and does not load in the Chat
tab. To use the plugin's skills and commands in Chat, add `kinotic-ai/agent-plugin` to
your claude.ai account under **Customize** → **Plugins** → **Add** → **Add marketplace**
and add `kinotic` from it.

**Codex** (CLI, IDE extension, and the ChatGPT desktop app)

```
codex plugin marketplace add kinotic-ai/agent-plugin
codex plugin add kinotic@kinotic
```

In the ChatGPT desktop app, the marketplace then appears as a source in the Plugins
Directory, where the plugin can be installed instead of running `codex plugin add`.

**Grok Build**

```
grok plugin install kinotic-ai/agent-plugin --trust
```

For local development, install from a checkout path instead
(`/plugin marketplace add /path/to/agent-plugin`,
`codex plugin marketplace add /path/to/agent-plugin`, or
`grok plugin install /path/to/agent-plugin --trust`).

**ChatGPT, Grok, and Grok Bot**

The chat apps connect to the Kinotic OS MCP server directly and get its tools without the
plugin's skills. Add `https://api.kinotic.ai/mcp` as a custom MCP server:

- **ChatGPT** — [chatgpt.com/plugins](https://chatgpt.com/plugins) → **+** → **Add custom
  MCP server**.
- **Grok** — [grok.com/connectors](https://grok.com/connectors) → **New Connector** →
  **Custom**. If Grok asks for a Client ID, enter `https://cursor.com/oauth/mcp-client.json`,
  leave the secret blank, and choose token auth method **none**.
- **Grok Bot** — add the URL as a custom MCP server under **Connect Apps**.

## Configuration

The plugin connects to Kinotic Cloud (`https://api.kinotic.ai/mcp`; its
portal is `https://portal.kinotic.ai`). The URL is a literal on purpose: the Claude
desktop app interpolates neither `${user_config.*}` plugin settings nor `${VAR:-default}`
env syntax — both reach its connector dialog as the raw placeholder and fail validation
(and `${user_config.*}` also has open Claude Code bugs: anthropics/claude-code#51573,
#51538).

To work against a different Kinotic OS (staging, self-hosted, local), add that
endpoint as its own MCP server alongside the plugin:

- **Claude Code** — `claude mcp add -s user --transport http kinotic-os-test <your endpoint URL>`.
  Without `-s user` the server binds to the directory the command ran in and is absent
  everywhere else, while a later add from another directory reports "already exists".
- **Claude desktop app** — Settings → Connectors → Add custom connector (`https` only)
- **Codex** — `codex mcp add kinotic-os-test --url <your endpoint URL>`, then
  `codex mcp login kinotic-os-test`.
- **Grok Build** — add the server to `~/.grok/config.toml` with Kinotic's Grok Build
  client ID:

  ```toml
  [mcp_servers.kinotic-os-test]
  url = "<your endpoint URL>"
  oauth_client_id = "https://kinotic.ai/oauth/grok-build-client.json"
  ```

The skills pick the Kinotic OS tools by the title each description begins with, so they
work the same through a manually added server. Two server-side settings gate a non-cloud
server. It must list the coding agent's client-metadata URL in
`kinotic.domain.oauth.allowedClientIds` (there is no dynamic client registration) —
`https://claude.ai/oauth/claude-code-client-metadata` for Claude Code,
`https://claude.ai/oauth/mcp-oauth-client-metadata` for the Claude desktop app's
connectors, `https://chatgpt.com/oauth/codex/client.json` for Codex,
`https://kinotic.ai/oauth/grok-build-client.json` for Grok Build,
`https://chatgpt.com/oauth/client.json` for ChatGPT, and
`https://cursor.com/oauth/mcp-client.json` for Grok and Grok Bot; the management server's
stock configuration ships all of them, so only an operator who overrides the list must
re-add them. And when its OAuth surface is reached at a different host than
`kinotic.managementApi.apiBaseUrl` (localhost behind a tunnel), it must set
`kinotic.managementServer.issuerBaseUrl`; a plain localhost server needs nothing. Missing
either makes OAuth fail as if the server never appeared.

After installing, sign in to the Kinotic OS server (`kinotic-os`, or the name you gave a
manually added one such as `kinotic-os-test`). In Claude Code, run `/mcp`, select the
server, and authenticate. Codex prompts for sign-in when the plugin is installed; run
`codex mcp login kinotic-os` to sign in again. In Grok Build, run `/mcps`, select the
server, and press `i`. The browser opens the Kinotic OS OAuth
flow — sign up from the login page if you have no account, then approve the consent
screen. The coding agent stores and refreshes the token automatically.

A local Kinotic, started with `kinotic local up`, is added the same way as `kinotic-local`
(`claude mcp add -s user --transport http kinotic-local http://localhost:58503/mcp`); its
portal's Onboarding page shows the command. Authenticate `kinotic-local`, and `kinotic-os` too
if you also work on Kinotic Cloud: with both connected, the skills work against the server
that holds a project, and ask which one to create a new application on. A local Kinotic
keeps projects' repositories on its own Git server rather than GitHub, and the skills clone
and push with a token Kinotic issues on either.

## What's inside

| Component | Purpose |
|---|---|
| `kinotic-os` MCP server | Remote streamable-HTTP MCP endpoint exposing Kinotic OS platform tools (application/project creation, project lookup, deployment status) secured by OAuth 2.1 |
| `create-app` skill | End-to-end onboarding: sign up or sign in to Kinotic OS, create the Application, set up the sign-in providers the user picks, create its first Project, handle repo provisioning (and GitHub linking where the server needs it), clone and push with a Kinotic-issued token, verify the scaffold, first entity and first push |
| `entities-and-persistence` skill | Entity classes and decorators, `bun run generate`, repository API, named queries, migrations, multi-tenancy |
| `services` skill | Publishing services with `@Publish`, zones and addressing, the organization scope a service host needs, service proxies, streaming |
| `frontend` skill | How the UI resolves the server URL, the UI build contract every published UI must honor, connecting browser and Node clients, authentication recipes, application users and OIDC, calling services from the UI |
| `user-specific-experience` skill | Offering the Kinotic assistant in an app: asking the app builder whether they want it, turning it on for the application, and adding the `kinotic-use` element (the "Kin" button and its chat drawer) where the builder wants it |
| `deploying` skill | Project SBOMs and informational vulnerability alerts; push-to-deploy: what the platform actually runs, the deployment job, checking status with `Project Service Find Deployment`, diagnosing failures, machine identities, what can be run locally |
| `new-app` command | Deterministic entry point that runs the create-app workflow: `/kinotic:new-app` in Claude Code, `/new-app` in Grok Build; Codex offers `create-app` as the plugin's setup skill |

## How a Kinotic app fits together

A push to the project repository's default branch is the whole pipeline. The deployment
runs a sandboxed build VM that checks the commit out, installs, runs `kinotic sync`
(which regenerates from the entity sources that changed, pushes and publishes the entity definitions and
named queries, and applies migrations) and builds every UI; then it leaves every
microservice of the commit with a running VM of its own, publishes every UI to its site,
and records the project's SBOM. Generation, definition or UI build failures stop the job
before it signals runtimes or publishes UIs; changes to the shared checkout and entity data
are not rolled back.

Three consequences shape every skill in this plugin:

- **Artifacts are discovered from the tree.** Every package under `packages/microservices`
  gets its own runtime workload, and every one under `packages/ui` with a `build` script is
  published as a site — its `dist` is uploaded under the site root as it is, and a build
  leaving no `dist/index.html` fails the deployment.
- **Hosting a `@Publish` service requires organization scope**, which the portal's
  Machines page does not mint. Running your services means pushing.
- **A published entity definition is additive-only.** The push publishes new entities and
  creates their storage, but from then on only new fields apply in place — a rename or
  type change needs a new entity with a `REINDEX` migration whose `SCRIPT` transforms
  renamed fields or changed values to match the destination mapping (see the persistence
  skill), or an un-publish that drops the index and its data.


Kinotic OS mints MCP tool names as opaque base-36 hashes (≤ 25 chars of `[0-9a-z]`),
so Claude Code permission names look like `mcp__plugin_kinotic_kinotic-os__5nwldv2gqljeygvmd1ywjl2z7`
— grant with a wildcard (`mcp__plugin_kinotic_kinotic-os__*`) rather than per-tool
literals. Each tool's description begins with its title (`Application Service Count: …`),
which is how the skills tell tools apart.

## Versioning

Every skill starts by comparing the installed plugin's `version` with the one on `main`
(`.claude-plugin/plugin.json`) and offers the user the update when `main` is newer, so bump
the version in all three manifests with every change to the skills or commands. The agent
also records the version a project has been brought up to in that project's
`.config/agent-plugin.json`, and when that is older than the installed plugin it offers the
user the upgrades the project is missing. All three are described in
`skills/create-app/references/plugin-version.md`.

When a change makes existing projects differ from new ones (code a package now exports, a
file that moved, a dependency that is gone), add an entry for it to
`skills/create-app/references/upgrades.md` under the version it is released as: what it
changes, how to detect a project that still needs it, the steps, and how to verify them.
Without an entry, projects created before the change keep the old shape.

The skills name no package version. A new project gets its versions from the project template,
and `skills/create-app/references/package-updates.md` has the agent keep every package of an
existing project current, so a skill describes what the newest packages do.

## End-to-end test checklist (maintainers)

Requires a running Kinotic OS (`kinotic-server`), a test GitHub org with the Kinotic
GitHub App installable, and a browser.

Run it in Claude Code, Codex, and Grok Build.

1. Add the local server alongside the plugin:
   `claude mcp add -s user --transport http kinotic-os-test http://localhost:58503/mcp`
   or `codex mcp add kinotic-os-test --url http://localhost:58503/mcp`, or the
   `~/.grok/config.toml` entry above with `url = "http://localhost:58503/mcp"`
   (a server reached through a tunnel at another host than its `apiBaseUrl` needs
   `kinotic.managementServer.issuerBaseUrl` for the OAuth flow to complete).
2. `/mcp` → `kinotic-os-test`, `codex mcp login kinotic-os-test`, or Grok's `/mcps` →
   `kinotic-os-test` → `i` → complete the OAuth flow, including one pass as a brand-new
   signup.
3. Ask the agent to create an app (or run `/kinotic:new-app TestApp`, `/new-app TestApp` in
   Grok Build):
   - Application and Project created; correct ids recorded.
   - With GitHub unlinked, on a server that runs no Gitea: the "GitHub is not linked" error is surfaced with dashboard
     instructions, and the same call succeeds after linking.
   - Repo provisioned from the template; `repoConnectionStatus` is `CONNECTED`.
   - Force a baseline failure (e.g. temporarily revoke contents permission) and verify
     the `INITIALIZATION_FAILED` → `retryRepoInitialization` path.
4. Clone the repo and compare against
   `skills/create-app/references/project-scaffold.md` — fix that reference, not the
   clone, if the template has drifted.
5. `bun install`, `bun run generate` (with a first entity), export it from
   `packages/domain/index.ts`, `bun run type-check`, commit, push. Then poll
   `Project Service Find Deployment` until `state.observed` is `RUNNING` at the pushed
   commit, confirm the entity definitions arrived published, and verify a `save()`
   round-trips without any manual step.
6. Push a commit whose entity sources do not generate (or whose UI build fails) and verify
   the deployment reports `FAILED` with a `failureMessage`. Check individual runtimes and
   entity state rather than assuming rollback; push a microservice that crashes on startup and verify
   `Microservice Deployment Service Find All For Project` reports it `FAILED`.
7. Spot-check skill triggering: "define a kinotic entity for orders" should load
   entities-and-persistence, "publish a service" the services skill, "why isn't my
   service running" the deploying skill, and none should fire on unrelated prompts.
