<!--
Copyright 2026 Resolve AI, Inc.
SPDX-License-Identifier: Apache-2.0
-->

<p align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="./assets/resolve-logo.svg"
    />
    <source
      media="(prefers-color-scheme: light)"
      srcset="./assets/resolve-logo-light.svg"
    />
    <img
      src="./assets/resolve-logo-light.svg"
      alt="ResolveAI"
      width="72"
    />
  </picture>
</p>

<h1 align="center">ResolveAI</h1>

<p align="center">
  <strong>Machines on call for humans.</strong>
</p>

<p align="center">
  AI agents that run your software, so your engineers can get back to building — now inside Claude Code, Codex, Cursor, Devin, and Pi.
</p>

<p align="center">
  <a href="https://resolve.ai">resolve.ai</a> · <a href="https://docs.resolve.ai/ai-assistant-plugins">Plugin docs</a>
</p>

---

Resolve is an AI SRE for production. Its agents join every on-call rotation to triage and investigate alerts, work alongside your engineers to get to root cause and fix, and capture the tribal knowledge of your systems along the way — trusted by engineering teams at Coinbase, DoorDash, Zscaler, Salesforce, and MSCI ([customer stories](https://resolve.ai/customers)).

This plugin brings that into your coding agent over MCP: open and steer investigations, ask follow-up questions, pull production context, and turn root-cause findings into pull requests without leaving your editor.

```text
https://agent.resolve.ai/mcp/v2
```

## Contents

- [How It Works](#how-it-works)
- [Install](#install)
- [Migrating from v1](#migrating-from-v1)
- [Authentication](#authentication)
- [Skills](#skills)
- [Live Progress](#live-progress)
- [Admin Plugin](#admin-plugin)
- [FAQ](#faq)

## How It Works

Ask your agent to:

```text
Show me recent Resolve investigations.
Summarize this investigation: https://agent.resolve.ai/chat/<investigation_id>
Ask Resolve what changed around the latency alert.
Apply the fix from this Resolve root-cause analysis.
```

The plugin connects your agent to Resolve over MCP and installs skills for listing alerts, reading investigations, starting new root-cause analyses, following live progress, asking questions, steering active investigations, reading cited files, and submitting feedback.

## Install

### Claude Code

```text
/plugin marketplace add resolve-ai-oss/resolve-ai-plugins
```

```text
/plugin install resolve-ai@resolve-ai-plugins
```

Restart Claude Code after installation. `/mcp` should show `resolve` connected.

### Codex

```sh
codex plugin marketplace add resolve-ai-oss/resolve-ai-plugins
codex plugin add resolve-ai@resolve-ai-plugins
codex mcp login resolve
```

Restart Codex after installation. `/mcp` should show `resolve` connected.

### Cursor

Cursor support is still being tested. Unless you are validating Cursor distribution, use Claude Code or Codex today. Treat these steps as the intended install path once marketplace distribution is fully validated.

1. In the Cursor Dashboard, open Plugins and add a team marketplace.
2. Import this repository:

   ```text
   https://github.com/resolve-ai-oss/resolve-ai-plugins
   ```

   Cursor reads `.cursor-plugin/marketplace.json`, which exposes both `resolve-ai` and `resolve-ai-admin`.

3. Assign the marketplace to the right distribution groups, then install `resolve-ai` from Cursor's marketplace panel. Restart Cursor — the `resolve` MCP server should appear in Settings → MCP.

For local testing before marketplace distribution, clone the repository and symlink the Cursor plugin directories into `~/.cursor/plugins/local`, then restart Cursor.

Cursor MCP install links and `cursor --add-mcp` install only an MCP server definition, not Resolve's skills — use the plugin marketplace for the full plugin. To re-discover new plugins added to the repository later, re-import the repository URL.

### Pi

Pi uses `pi-mcp-adapter` plus a Pi package manifest; it does not read the Claude/Codex/Cursor plugin manifests.

```sh
pi install npm:pi-mcp-adapter
pi install git:github.com/resolve-ai-oss/resolve-ai-plugins
```

`pi install` loads the skills and Pi guidance extension but does **not** merge MCP servers into your Pi config. Add a `resolve` HTTP MCP server pointing at the [Resolve MCP URL](#other-mcp-clients) to your Pi config (`~/.pi/agent/mcp.json`).

Restart Pi, then run `/mcp reconnect resolve` (or ask Pi to connect Resolve); the first connection opens the browser OAuth flow — no API key needed. Resolve skills appear as Pi commands such as `/skill:overview` and `/skill:ask`.

### Devin

Devin installs `resolve-ai` from this repository. The plugin ships the [skills](#skills) and an HTTP MCP server. Resolve accepts Devin's callback (`https://api.devin.ai/mcp/oauth/callback`, including enterprise and custom-domain Devin) through dynamic client registration, so there is no client id to create and no API key to paste. Each person signs in with their own Resolve account.

**Devin Cloud**

1. Open **Customize → Plugins → Add plugin → From repository**.
2. Repository: `resolve-ai-oss/resolve-ai-plugins`. Subdirectory: `plugins/devin/resolve-ai`.
3. Install, then choose **Connect** and sign in to Resolve.
4. On the server page, choose **Test tools**. `get_investigation` and `get_chat` should be listed.

Skills show up as `/resolve-ai:overview`, `/resolve-ai:ask`, and the rest.

**Devin CLI**

```sh
devin plugins install resolve-ai-oss/resolve-ai-plugins#plugins/devin/resolve-ai
devin mcp login resolve
```

`devin plugins install` also records the plugin for Devin Cloud. `devin mcp login resolve` opens the browser sign-in. Resolve ignores an extra OAuth `resource` parameter, so the default login works. No `--oauth-client-id` is required.

**Server only, without the skills**

Open **Customize → MCPs → + → New MCP** (or **Add custom MCP** to share it with the organization). Name the server `resolve`, set the transport to **HTTP**, leave authentication on **Automatic**, and set the server URL to the address below. When you share it with the organization, set **Access** to **Personal**, so each member signs in to Resolve with their own account. **Organization** access is one shared connection: whoever connects becomes the Resolve identity for every member's sessions and in Resolve's audit trail. The plugin defaults to Personal through `"tokenScope": "user"`.

```text
https://agent.resolve.ai/mcp/v2
```

The same connection from the CLI:

```sh
devin mcp add -s user resolve https://agent.resolve.ai/mcp/v2
devin mcp login resolve
```

That path gets the MCP tools and not the skills. Guide: [Devin MCP](https://docs.devin.ai/work-with-devin/mcp).

From a Resolve investigation or chat, **Continue in Devin** copies a prompt that names the canvas. Paste it into Devin. With the server connected, Devin calls `get_investigation` or `get_chat` instead of starting over.

**The other direction: Resolve calling Devin**

To let Resolve agents call Devin, add an **MCP Integration** in Resolve (Integrations → MCP Integration) pointed at:

```text
https://mcp.devin.ai/mcp
```

Authenticate with a Devin API key:

- **An org-scoped service-user key** needs only the bearer token. The token method works.
- **An enterprise or personal key** also needs an `X-Org-Id` header. The token method sends only `Authorization`, so choose custom headers instead and add both:

  ```text
  Authorization: Bearer <key>
  X-Org-Id: <Devin org id>
  ```

Use a service-user key (`cog_…`) rather than a legacy `apk_` key if the agents should open sessions, not only read wiki docs. Devin's own setup for that server is [Devin MCP](https://docs.devin.ai/work-with-devin/devin-mcp).

## Migrating from v1

Resolve MCP moved to `/mcp/v2`, with OAuth and the plugin install flow above.

### Claude Code, Codex, or Cursor

If you previously configured Resolve MCP manually:

1. Remove the old Resolve MCP server entry.
2. Remove any old `RESOLVE_API_KEY` from your shell profile or host config.
3. Install `resolve-ai` from the plugin marketplace using [Install](#install).
4. Sign in with OAuth when prompted.
5. Restart your host. `/mcp` should show `resolve` connected.

### Other MCP clients

Devin is covered in [Devin](#devin): install the plugin, or add the HTTP server. Do not use a bearer token.

For other MCP clients that do not support this plugin, point the client at:

```text
https://agent.resolve.ai/mcp/v2
```

These clients get the same Resolve MCP tools, but not the bundled plugin skills. Authenticate with a `RESOLVE_API_KEY` ([how to generate one](#how-do-i-generate-a-resolve-api-key)) sent as a bearer token. Most hosts take either a static header or a token env var:

```jsonc
// header-based hosts
"resolve": {
  "type": "http",
  "url": "https://agent.resolve.ai/mcp/v2",
  "headers": { "Authorization": "Bearer ${RESOLVE_API_KEY}" }
}
```

```toml
# Codex-style hosts
[mcp_servers.resolve]
url = "https://agent.resolve.ai/mcp/v2"
bearer_token_env_var = "RESOLVE_API_KEY"
```

```jsonc
// Cursor mcp.json — references env vars as ${env:NAME}, not the bare ${NAME}
"resolve": {
  "type": "http",
  "url": "https://agent.resolve.ai/mcp/v2",
  "headers": { "Authorization": "Bearer ${env:RESOLVE_API_KEY}" }
}
```

### REST API only

If you only call the Resolve REST API and do not use MCP, no action is needed.

## Authentication

The MCP transport uses OAuth. On first connect, Claude Code, Codex, Cursor, Devin, or Pi discovers Resolve OAuth from `https://agent.resolve.ai/mcp/v2` and prompts you to sign in.

You do not need to generate or export `RESOLVE_API_KEY` for normal plugin usage. Identity and access scope come from the OAuth sign-in.

Cursor uses a fixed OAuth callback for all MCP servers:

```text
cursor://anysphere.cursor-mcp/oauth/callback
```

If a Resolve deployment whitelists redirect URIs instead of relying only on Dynamic Client Registration, that callback must be registered on the Resolve OAuth app.

### Signing in from a remote machine

On a devbox or over SSH, sign in with `--no-browser`:

```sh
claude mcp login plugin:resolve-ai:resolve --no-browser   # Claude Code
codex mcp login resolve --no-browser                      # Codex
```

Open the printed link on your laptop, choose **On another machine**, then paste the link Resolve shows into the terminal.

## Skills

| Skill            | Use it for                                                                                            |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| `alerts`         | List and filter firing alerts by team, time range, label, severity, or auto-investigation status.     |
| `ask`            | Ask Resolve a question, either in a new chat or as a follow-up to an existing chat or investigation.  |
| `apply-fix`      | Translate Resolve's root-cause findings into local code changes and a PR.                             |
| `chats`          | List recent Resolve chats and see which ones are still running.                                       |
| `demo`           | Run a guided tour of Resolve using live data from the connected org.                                  |
| `feedback`       | Capture a verdict on an investigation, chat answer, or the product when work wraps up, and submit it. |
| `help-resolve`   | Explain Resolve and route the user to the right workflow.                                             |
| `investigate`    | Open an existing Resolve investigation or start a new RCA from a problem description.                 |
| `investigations` | List and filter recent investigations by team, run type, use case, and time range.                    |
| `overview`       | Get a compact snapshot of investigations, alerts, and chats.                                          |
| `prod-context`   | Pull production context before implementing a risky code, infra, config, or migration change.         |
| `steer`          | Send a finding, hypothesis, or directive into an active Resolve investigation.                        |

The underlying MCP tools include `get_investigation`, `start_investigation`, `ask`, `get_chat`, `list_chats`, `list_investigations`, `list_alerts`, `steer_investigation`, `read_file`, `upload_attachment`, and `submit_feedback`, plus `list_issues`, `search_issues`, `get_issue`, `edit_issue` and `link_issue` for orgs with Issues enabled.

## Live Progress

Some Resolve operations are long-running. `ask`, `start_investigation`, and `steer_investigation` may return a `stream_command`, which is a self-contained `curl` command for following live progress.

The host agent runs that command in the background and reads stdout until the operation completes. The command carries a short-lived scoped watch token, so no API key is needed.

## Admin Plugin

This marketplace also ships `resolve-ai-admin`, a companion plugin for administrators who manage Resolve integrations and teams.

| Skill                | Use it for                                                                                                 |
| -------------------- | ---------------------------------------------------------------------------------------------------------- |
| `create-integration` | Route a new data source to the right setup path: SaaS REST API, satellite-backed config, or UI/OAuth flow. |
| `debug-integration`  | Diagnose or explain a failing or quiet integration.                                                        |
| `satellite-configs`  | Edit a satellite Helm `values.yaml` for satellite-backed integrations and networking.                      |
| `team-onboarding`    | Create or change a team: members and roles, linked groups, channels, and the alerts it owns.               |

`resolve-ai-admin` has no MCP server of its own. It reuses the `resolve-ai` plugin's `/mcp/v2` connection and hands off to `resolve-ai:ask`, so install `resolve-ai` first.

```text
/plugin install resolve-ai-admin@resolve-ai-plugins
```

For Devin, install the same companion from this repository's `plugins/devin/resolve-ai-admin` subdirectory. It requires `resolve-ai`, so install that first (or let Devin install it from `requiredPlugins`).

```sh
devin plugins install resolve-ai-oss/resolve-ai-plugins#plugins/devin/resolve-ai-admin
```

For Cursor, install `resolve-ai-admin` from the same team marketplace after `resolve-ai`. Keep it optional unless every developer in the group manages Resolve integrations.

## FAQ

### How do I generate a Resolve API key?

If you use the plugin in Claude Code, Codex, Cursor, Devin, or Pi, you don't need one — sign-in is handled by OAuth (see [Authentication](#authentication)). An API key is only for MCP clients that cannot run that sign-in, and for direct REST API access.

For a client that cannot sign in, create a personal API token in Resolve:

1. Sign in to Resolve and open **Personal API Tokens** at `https://agent.resolve.ai/personal-tokens`.
2. Click **Create Personal Token** and copy the value — it's shown only once, so if you lose it you'll need to generate a new one.

Use that token as your `RESOLVE_API_KEY`.

### Do I need to clone the repo?

No for Codex and Claude Code — both add the GitHub marketplace directly. For Cursor, no-clone install requires the public Cursor Marketplace or a team/private marketplace; local testing still uses a checkout.

### Does `resolve-ai-admin` replace `resolve-ai`?

No. `resolve-ai-admin` is optional and requires `resolve-ai` to be installed alongside it.
