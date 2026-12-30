# Coding agent specifics

What differs between the coding agents this plugin runs in: where its manifest is, and the
commands that update it, sign in to a Kinotic server and add another one. Everything else in
the skills is the same in every coding agent.

## Manifest and latest version

- **Installed manifest**, relative to the plugin's root: `.claude-plugin/plugin.json` in
  Claude Code and the Claude desktop app, `.codex-plugin/plugin.json` in Codex. Both carry
  the same version.
- **Latest manifest**:
  `https://raw.githubusercontent.com/kinotic-ai/agent-plugin/main/.claude-plugin/plugin.json`

## Update the plugin

- **Claude Code:** `claude plugin marketplace update kinotic`, then
  `claude plugin update kinotic@kinotic`. The new version loads after the user runs
  `/reload-plugins` or starts a new session; ask them to do that, then continue the task.
- **Claude desktop app:** run the Claude Code commands above if the shell has the
  `claude` CLI. Otherwise ask the user to update the Kinotic plugin from the app's plugin
  settings and start a new conversation.
- **Codex:** `codex plugin marketplace upgrade kinotic`, then
  `codex plugin add kinotic@kinotic`. The new version loads in a new session; ask the user
  to start one and continue the task there.

## Sign in to the server

- **Claude Code** — run `/mcp`, select `kinotic-os`, and authenticate.
- **Codex** — installing the plugin prompts for sign-in; to sign in again, run
  `codex mcp login kinotic-os` in a terminal.

## Add another server

- **Claude Code** — `claude mcp add -s user --transport http kinotic-os-test <url>`
  (`-s user` so it follows the user into every project directory).
- **Codex** — `codex mcp add kinotic-os-test --url <url>`, then
  `codex mcp login kinotic-os-test`.

## Client-metadata URL

The URL a Kinotic server lists in `kinotic.domain.oauth.allowedClientIds`:

- **Claude Code** — `https://claude.ai/oauth/claude-code-client-metadata`
- **Codex** — `https://chatgpt.com/oauth/codex/client.json`
