# Deploy Agent Gigastack on Railway

Browser terminal with 8 open-source coding agents, all wired to MultiVibe

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-gigastack)

## About

[Agent Gigastack](https://github.com/greqone/agent-gigastack) is a browser terminal with eight open-source CLI coding agents (Codex CLI, OpenCode, Kilo CLI, Crush, Qwen Code, Cline CLI, Goose and Aider), all preconfigured to use a self-hosted [MultiVibe](https://github.com/thibautrey/multivibe) AI gateway. Add your provider accounts once in MultiVibe and every agent can use them through one endpoint and one key.

The template deploys two services:
- **agents**: a web terminal (ttyd + tmux) behind HTTP Basic auth, with a Termux-style key bar (Esc, Tab, Ctrl, Alt, arrows, Paste) so it works on a phone. The tmux session keeps running when you close the tab. A volume at `/data` keeps your home directory, agent settings and projects (`/data/workspace`).
- **multivibe**: the MultiVibe gateway built from source, with its dashboard and OpenAI-compatible `/v1` API on its own domain and a volume at `/data` for accounts and traces.

On first start the agents service writes each agent's settings to point at MultiVibe over Railway's private network (`multivibe.railway.internal:1455`) with MultiVibe's generated `PROXY_API_KEY`. The Railway CLI is installed too, and its skills and MCP server are added to the agents that support them. The first build takes several minutes.

**After deploy:**
1. Open the **multivibe** domain and sign in with `ADMIN_TOKEN` from that service's Variables. Add your provider accounts (OpenAI-compatible APIs, OpenRouter, Mistral, Z.ai, Qwen, Kimi and more).
2. Set `AGENT_MODEL` on the **agents** service to a model id or alias that MultiVibe serves (default `gpt-5.5`). After a change, run `configure-agents --force` in the terminal.
3. Open the **agents** domain and sign in as `coder` with `TERMINAL_PASSWORD` from the Variables. Type `agents` for a menu or run an agent by name (`codex`, `opencode`, `kilo`, `crush`, `qwen`, `cline`, `goose`, `aider`).
4. Optional: run `railway login --browserless` in the terminal so the agents can manage your Railway projects.

Anyone with the terminal password can run commands in the container and read the MultiVibe key, so treat it like an SSH key. Only connect provider accounts you are entitled to use this way: some consumer subscriptions do not allow use through a third-party gateway.

**Claude Code** is not bundled. Set `INSTALL_CLAUDE_CODE=true` and it is installed on first start from Anthropic's official installer; you use it under Anthropic's terms. It talks to MultiVibe's Anthropic-compatible endpoint, which needs a model whose upstream supports the Responses API.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agents | [greqone/agent-gigastack](https://github.com/greqone/agent-gigastack) (branch: main) | Web service |
| multivibe | [thibautrey/multivibe](https://github.com/thibautrey/multivibe) (branch: main) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | agents | 7681 | Port of the web terminal. |
| `AGENT_MODEL` | agents | gpt-5.5 | Default model id or alias every agent starts with. Must be served by MultiVibe; run configure-agents --force after changing it. |
| `TERMINAL_USER` | agents | (secret) | Login name of the web terminal (HTTP Basic auth). |
| `MULTIVIBE_API_KEY` | agents | (secret) | MultiVibe proxy API key the agents send as Bearer token. |
| `TERMINAL_PASSWORD` | agents | (secret) | Password of the web terminal. Generated per deployment; anyone with it can run commands in the container. |
| `MULTIVIBE_BASE_URL` | agents | - | MultiVibe origin on the private network (without /v1). Every agent is configured to use it. |
| `INSTALL_CLAUDE_CODE` | agents | false | Set to true to install Claude Code from Anthropic's official installer on first start (used under Anthropic's terms). |
| `PORT` | multivibe | 1455 | Public port (the Rust edge). |
| `GIT_SHA` | multivibe | railway | Build label shown in /health. |
| `BUILD_ID` | multivibe | railway | Build label shown in /health. |
| `STORE_PATH` | multivibe | /data/accounts.json | Provider accounts store (on the volume). |
| `ADMIN_TOKEN` | multivibe | (secret) | Dashboard/admin login token. Generated per deployment. |
| `JOBS_DB_PATH` | multivibe | /data/jobs.sqlite | Jobs database. |
| `MODULES_PATH` | multivibe | /data/modules | Installed modules. |
| `V1_EDGE_PORT` | multivibe | 1455 | Port the Rust edge listens on. |
| `PROXY_API_KEY` | multivibe | (secret) | API key clients send as Bearer to /v1. Generated per deployment. |
| `PUBLIC_BASE_URL` | multivibe | - | Public origin of the gateway. |
| `TRACE_FILE_PATH` | multivibe | /data/requests-trace.jsonl | Request trace journal. |
| `OAUTH_STATE_PATH` | multivibe | /data/oauth-state.json | OAuth state. |
| `V1_EDGE_JOBS_PATH` | multivibe | /data/v1-edge-jobs.json | Edge jobs state. |
| `TRACE_INCLUDE_BODY` | multivibe | false | Do not store prompt bodies in traces. |
| `CODEX_PROJECTS_PATH` | multivibe | /data/codex-projects.json | Codex project registry. |
| `TRACE_INCLUDE_HEADERS` | multivibe | false | Do not store request headers in traces. |
| `V1_EDGE_MODELS_CACHE_PATH` | multivibe | /data/v1-edge-models-cache.json | Cached provider model lists. |
| `V1_EDGE_UPSTREAM_TIMEOUT_MS` | multivibe | 600000 | Upstream inference timeout (10 min) so slow models are not cut off. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "if [ ! -f /app/modules/security/multivibe.module.json ]; then mkdir -p /app/modules/security && node -e 'fetch(process.argv[1]).then(r=>{if(!r.ok)throw new Error(String(r.status));return r.arrayBuffer()}).then(b=>process.stdout.write(Buffer.from(b)))' https://codeload.github.com/thibautrey/multivibe-security-module/tar.gz/refs/heads/main | tar xz --strip-components=1 -C /app/modules/security && echo 'security module fetched' || echo 'security module download failed' >&2; fi; exec /usr/local/bin/start-multivibe.sh"`
- **Healthcheck:** `/health`

**Category:** AI/ML · **Languages:** Shell, HTML, Dockerfile, TypeScript, Rust, JavaScript, CSS, Go, Swift, PowerShell, C, Python, Inno Setup, Ruby

[View on Railway →](https://railway.com/deploy/agent-gigastack)
