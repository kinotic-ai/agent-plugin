# Kinotic

Build, deploy and run full applications on [Kinotic](https://kinotic.ai) by describing what you
want. The plugin connects Claude or Codex to your Kinotic account and teaches it how Kinotic
applications are built, so it can take you from an idea to a working app with a database,
backend services, a web UI and user sign-in.

Kinotic Cloud is free while it is in beta. An organization can have two applications, each with
one microservice.

## What you can ask for

- "Create a new Kinotic app for tracking customer orders."
- "Let people sign in to my app with Google."
- "Add a due date to orders and show overdue ones first."
- "Deploy my changes."
- "Why isn't my Kinotic service running?"

## Get started

**1. Install the plugin.**

In Claude Code:

```
/plugin marketplace add kinotic-ai/agent-plugin
/plugin install kinotic@kinotic
```

In Codex:

```
codex plugin marketplace add kinotic-ai/agent-plugin
codex plugin add kinotic@kinotic
```

In the ChatGPT desktop app, you can then install it from the Plugins Directory instead of
running the second command.

**2. Sign in to Kinotic.** In Claude Code, run `/mcp`, select `kinotic-os`, and authenticate.
Codex asks you to sign in when you install the plugin. Your browser opens the Kinotic login
page, where you can also create an account, and then asks you to approve the connection.

**3. Ask for an app**, or run `/kinotic:new-app` in Claude Code.

You need [Git](https://git-scm.com) and [Bun](https://bun.sh) on your computer to work on an
app's code.

## What's included

| Skill | What it helps with |
|---|---|
| `create-app` | Signing up, creating an application and its project, and setting up how people sign in |
| `entities-and-persistence` | Defining your data, storing and searching it, and changing it safely later |
| `services` | Writing backend services and calling them |
| `frontend` | Building the web UI and connecting it to your data, services and sign-in |
| `user-specific-experience` | Adding the Kinotic assistant to your app |
| `deploying` | Deploying, checking on a deployment, and finding out why one failed |

The plugin also includes the `new-app` command and a connection to the Kinotic MCP server,
which gives Claude or Codex the tools to manage your Kinotic applications.

## What it does on your computer

The plugin is made of instructions and a server connection. It has no scripts, hooks or
background programs of its own. When you ask for work on an app, your coding agent may:

- **Use your Kinotic account** through `https://api.kinotic.ai/mcp`, to create and change
  applications and projects, set up sign-in, and read deployments and logs. What it sends is
  what those actions need, such as the names and settings you choose.
- **Clone and push your project's Git repository**, with a token that Kinotic issues for that
  one repository and that expires in an hour. It does not use your own GitHub credentials.
  Pushing to the default branch deploys the app.
- **Install and update the project's packages** from npm with Bun, and run the project's own
  build, code generation and type checks.
- **Check for a newer version of the plugin** once per session, by reading a file from this
  repository on GitHub. It asks before it updates.
- **Record the plugin's version** in your project, in `.config/agent-plugin.json`.

You can review or remove the connection in the
[Kinotic portal](https://portal.kinotic.ai) under **Account → Connected apps**.

## Use your own Kinotic server

To use a self-hosted or local Kinotic, add it beside the plugin's own server and sign in to it
the same way. In Claude Code:

```
claude mcp add -s user --transport http kinotic-os-test <your server's URL>
```

In Codex:

```
codex mcp add kinotic-os-test --url <your server's URL>
codex mcp login kinotic-os-test
```

A local Kinotic started with `kinotic local up` is at `http://localhost:58503/mcp`.
[CONTRIBUTING.md](CONTRIBUTING.md) covers the server's own settings and connecting chat apps.

## Help and more

- [Documentation](https://kinotic.ai/getting-started/introduction)
- [Contact us](https://kinotic.ai/contact) or
  [report a problem](https://github.com/kinotic-ai/agent-plugin/issues)
- [Privacy policy](https://kinotic.ai/privacy) and [terms](https://kinotic.ai/terms)

For Grok Build, use [kinotic-ai/grok-plugin](https://github.com/kinotic-ai/grok-plugin).
Licensed under [Apache 2.0](LICENSE).
