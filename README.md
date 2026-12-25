# Moonvers Skill

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Deploy with your AI agent](https://img.shields.io/badge/deploy%20with-your%20AI%20agent-6E40C9.svg)](https://moonvers.com/connect/?utm_source=github&utm_medium=moonbase-skill&utm_campaign=gh-launch)

**AI built your app. Moonvers runs everything else.**
Hosting, database, domains, analytics, rollbacks, team access — and more. All in one platform, all run by your AI agent.

This repository is the **Moonvers Skill**: instructions that teach any AI coding agent how to work with Moonvers. With it, your agent can deploy a project, read why a deploy failed, set environment variables, connect a custom domain, roll back to an earlier version, invite teammates, read visitor stats, and download a project's source. Each project can have a managed PostgreSQL database (up to one per project, on every plan, Free included).

**Quick install:** add the connector `https://mcp.moonvers.com` to your AI tool ([setup per tool](https://moonvers.com/connect/?utm_source=github&utm_medium=moonbase-skill&utm_campaign=gh-launch)), or get the Skill file for your tool at [moonvers.com/skill/](https://moonvers.com/skill/?utm_source=github&utm_medium=moonbase-skill&utm_campaign=gh-launch). Details in [Install](#install).

**Current revision:** `r187` (2026-12-25) · [What changed](CHANGELOG.md) · [All releases](https://github.com/Moonbasecloud/moonbase-skill/releases)

### → [moonvers.com](https://moonvers.com/?utm_source=github&utm_medium=moonbase-skill&utm_campaign=gh-launch)

## Two ways your agent works with Moonvers

1. **Moonvers MCP: recommended.** Add a connector with this address to Claude, ChatGPT, Cursor or another assistant that supports connectors:

   ```text
   https://mcp.moonvers.com
   ```

   You sign in to Moonvers in the browser and approve access. No API key is needed on this path, and nothing secret goes into the chat. Setup steps per tool: [Connect your AI](https://moonvers.com/connect/?utm_source=github&utm_medium=moonbase-skill&utm_campaign=gh-launch).
2. **This Skill.** It gives the agent the full guide: how to prepare a project, what each result means and what to tell you. Use it alongside the connector, or on its own in tools without connectors.

An API key is only for your own automation, such as CI or a script that calls the Moonvers API. Keep it in a secret manager or an environment variable. Never paste it into a chat.

## Setup guide

Choose your tool in [Connect your AI](https://moonvers.com/connect/?utm_source=github&utm_medium=moonbase-skill&utm_campaign=gh-launch). Codex and other agents that read `AGENTS.md` can use the Skill file from `dist/`.

## What the connector can do, and what it may touch

| Permission | What it covers | Tools |
|---|---|---|
| Read projects (granted by default) | See projects, versions, logs, domains, members, visitor numbers, status; check a project before a deploy, and whether a name is free; list old versions to delete (the person deletes them on the project's Versions screen in the Moonvers app) | `list_projects` `project_info` `deploy_status` `project_health` `check_project` `check_name` `list_versions` `list_env` `domain_status` `deploy_logs` `visitor_stats` `launch_check` (per project) `list_members` `import_status` (only where switched on) `platform_status` `delete_versions` |
| Deploy and manage projects (granted by default) | Deploy, change settings, domains, variables, members, password protection; open the database export page | `create_project` `deploy` `redeploy` `create_upload` `upload_files` `commit_upload` `rollback` `set_env` `delete_env` `add_domain` `verify_domain` `remove_domain` `pause_project` `resume_project` `set_password` `remove_password` `invite_member` `set_member_role` `remove_member` `export_database` |
| See plan and usage (granted by default) | Plan and usage, read-only | `account_usage` `upgrade_link` |
| Start deleting a project (only when the assistant asks for it by name) | Starts a deletion; the person finishes it in the Moonvers app | `delete_project` |
| Delete old versions (only when the assistant asks for it by name) | Not used for deleting: the person deletes old versions for good on the project's Versions screen in the Moonvers app | none |
| Replace a database (only when the assistant asks for it by name) | Gets a project's Moonvers database ready to be replaced with a copy of another PostgreSQL database and shows a preview; the person starts the import, and any roll back, in the Moonvers app | `import_database` (only where switched on) |
| Download source files (only when the assistant asks for it by name) | The raw source ZIP, which may contain secrets | `download_source` |
| No permission | The build guide | `get_build_guide` |

Your client sends the permissions it wants; you approve them in the browser, and you can review connected apps in your account. An assistant that asks for nothing gets only the first three rows, plus the build guide. Some tools are available only on accounts or projects where Moonvers has switched them on. Moonvers asks a new connection only for those three; the other permissions are given only to an assistant that asks for them by name, and you approve each one. Deleting old versions for good is done by you on the project's Versions screen in the Moonvers app, not by the assistant.

## Install

This repository is also a plugin package: the Skill plus Moonvers MCP, in one install. Pick your tool. On first use you sign in to Moonvers in the browser and approve access; there is no API key to paste.

**Claude Code** (inside a session):

```text
/plugin marketplace add Moonbasecloud/moonbase-skill
/plugin install moonbase@moonbase
```

**Codex CLI**: run this, then open `/plugins` and select Moonvers MCP. The package ID is `moonbase`.

```bash
codex plugin marketplace add Moonbasecloud/moonbase-skill
```

**Gemini CLI:**

```bash
gemini extensions install https://github.com/Moonbasecloud/moonbase-skill
```

**Kiro:** Powers panel, Add Custom Power, Import power from a repository URL, then enter `https://github.com/Moonbasecloud/moonbase-skill`.

**Cursor:** a team admin can import this repository as a team marketplace (Dashboard, Plugins & MCPs, Add Marketplace, Import from Repo). For one person, add the connector: [connect Cursor](https://moonvers.com/connect/?utm_source=github&utm_medium=moonbase-skill&utm_campaign=gh-launch).

**Cline:** ask Cline to set up Moonvers MCP from this repository; the steps it needs are in [`llms-install.md`](llms-install.md).

**Claude and ChatGPT in the browser, VS Code and others:** add the connector `https://mcp.moonvers.com`, as in [Connect your AI](https://moonvers.com/connect/?utm_source=github&utm_medium=moonbase-skill&utm_campaign=gh-launch).

What was tested: on 2026-11-25 a local copy of this package passed `claude plugin validate` and installed with Claude Code 2.1.251 (the Skill and the connector were both listed; sign-in was not part of that test). The Codex, Gemini CLI, Kiro, Cursor and Cline steps follow each tool's published documentation read on that date and have not been run by us yet.

### What the plugin connects to

- **One remote server:** `https://mcp.moonvers.com`, run by Moonvers, with OAuth sign-in. What it may do is in [What the connector can do](#what-the-connector-can-do-and-what-it-may-touch).
- **Nothing else runs on install:** no hooks, no install scripts, no local server, no telemetry in the plugin. The Skill's two helper scripts run only when your agent runs them.
- [Privacy](https://moonvers.com/privacy/) · [Terms](https://moonvers.com/terms/) · [Contact](https://moonvers.com/contact/)

## Install the Skill

The Skill alone, without the plugin:

- **Easiest:** [moonvers.com/skill/](https://moonvers.com/skill/?utm_source=github&utm_medium=moonbase-skill&utm_campaign=gh-launch) has the right file for your tool.
- **From this repo:** take the file for your tool from `dist/`, or drop the whole `moonbase/` folder into a Claude-compatible assistant:
  - `AGENTS.md`: the cross-tool standard, for Codex and other agents that read it
  - `moonbase.mdc`: Cursor rule
  - `CLAUDE-snippet.md`: Claude Code
  - `copilot-instructions.md`: GitHub Copilot
  - `chatgpt-instructions.txt`: ChatGPT custom GPT
  - `gemini-gem-instructions.md`: Gemini Gem
- **From a release:** each [release](https://github.com/Moonbasecloud/moonbase-skill/releases) carries the `.skill` bundle, the kit ZIP and the single-file guide.
- **For agent builders:** the discovery index is at `https://app.moonvers.com/.well-known/agent-skills/index.json`.

Example: *"Build me a booking app for my yoga studio, with a database for clients and classes, and launch it on Moonvers."* Your agent writes the app, Moonvers creates its PostgreSQL database on deploy, and you get a live HTTPS link. Then keep going in the same chat: *"Add a page for monthly passes."* *"Connect my domain."* *"Roll back to yesterday's version."*

## Staying up to date

The Skill is versioned with the product (`rNN`). The revision you have is in [`VERSION`](VERSION) and in the "Skill version" section of `moonbase/SKILL.md`. The current published revision is always at:

```text
https://app.moonvers.com/skill/version.json
```

If its `revision` is higher than yours, download the new files from [moonvers.com/skill/](https://moonvers.com/skill/) or the latest release. Agents connected through Moonvers MCP read the current guide from Moonvers itself (the connector's `get_build_guide` tool), so they never depend on an old local copy.

## What's in this repo

- **`moonbase/`**: the Skill: `SKILL.md` plus `references/` (what Moonvers is, getting started, deploying for you, building for Moonvers, what your app needs, builder platforms, API and CI, custom domains, versions and rollback, sharing and team access, Mission Control, account, billing, troubleshooting, safety and support) and the helper `scripts/`.
- **`skills/moonbase/`**: the same Skill, in the folder plugin formats read. Generated at each release; identical to `moonbase/`.
- **Plugin manifests** (version `1.187.0`, from the Skill revision): `plugin.json` and `mcp.json` ([Agent Plugins](https://agent-plugins.org)), `.agents/`, `.claude-plugin/`, `.cursor-plugin/`, `gemini-extension.json`, `lhm.plugin.json`, with `llms-install.md` and `assets/`.
- **`dist/`**: ready-made files per tool, generated from `moonbase/` for each release.
- **`moonbase-guide.md`**: the whole Skill as one file, for chats that take a single file.
- **`build.mjs` / `adapters.json`**: the build that makes every format from `moonbase/` (`node build.mjs kit <folder>`).

## Safe by default

This repo is documentation, plugin manifests, helper scripts and a build script. It holds no secrets. When the helper script packages a project, `.env` files, `node_modules` and `.git` are always left out.

## More

[Docs](https://docs.moonvers.com/docs/getting-started/) · [llms.txt](https://moonvers.com/llms.txt) · [Changelog](https://moonvers.com/changelog/) · [Status](https://moonvers.com/status/) · [Security](https://moonvers.com/security/) · [Support](https://moonvers.com/contact/)

Found a security issue? Please don't open a public issue. Report it as described at [moonvers.com/security/](https://moonvers.com/security/).

## Contributing

Issues and pull requests are welcome. Keep facts accurate against the live product. Moonvers publishes these files from its source copy of the Skill. Accepted changes appear here with the next release.

## License

MIT. See [LICENSE](LICENSE).
