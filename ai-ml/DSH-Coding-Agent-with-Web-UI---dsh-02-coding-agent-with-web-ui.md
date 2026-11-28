# Deploy DSH Coding Agent with Web UI on Railway

Always-on coding agent built on DeepSeek Harness, with plugins and web UI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dsh-02-coding-agent-with-web-ui)

## About

Run DSH (`dsh`), the open-source agent harness built on DeepSeek Harness, as an always-on coding agent with its browser UI. It reads and edits files, runs commands, delegates to subagents, schedules tasks and loads plugins, while sessions, settings and workspaces stay on a Railway volume. This is a community template, not affiliated with or endorsed by DeepSeek.

Upstream runs the Web UI with `npx @deepseek-ai/dsh web` on `127.0.0.1:3080`, so it lives only as long as your laptop does. This template installs the pinned npm release 0.2.1-rc.2 in one container and keeps the Harness on loopback, following upstream's reverse-proxy guide. A Caddy reverse proxy in the same container owns the public port: it asks for a generated password first, then hands your browser the Harness's own login token, so you sign in once and the Harness's signed session cookie keeps you signed in for 30 days, across restarts. Railway's edge supplies HTTPS. The agent runs as an unprivileged user with upstream's sandbox and approval prompts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| deepseek-harness | [baranberkay96/dsh-railway](https://github.com/baranberkay96/dsh-railway) (branch: main) (root: /services/deepseek-harness) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | IANA time zone for the agent's clock and scheduled tasks (e.g. Europe/Istanbul). |
| `PORT` | 8080 | Port of the built-in password gate (Caddy). Railway's healthcheck and public domain use it; keep 8080 unless you also change the domain's target port. |
| `DEEPSEEK_API_KEY` | (secret) | Optional. DeepSeek API key (platform.deepseek.com) for the default model and web search. You can instead save it in the Web UI under Settings > Models, which also supports other providers. |
| `DSH_WEB_PASSWORD` | (secret) | Web UI password, generated at deploy. Copy it from this variable to sign in. The service refuses to start if it is empty or shorter than 12 characters. |
| `DSH_WEB_USERNAME` | (secret) | Username for the Web UI login prompt (letters, digits, '.', '_' or '-'). |
| `DSH_TRUSTED_HOSTS` | - | Optional. Extra host names the Web UI is reached through, comma-separated (e.g. a custom domain like agent.example.com). The Railway domain is trusted automatically. |
| `DSH_PERMISSION_MODE` | workspace-write | Default permission preset for new sessions: read-only, workspace-write (upstream default, asks before wider access) or danger-full-access (no sandbox, no approval prompts). Can also be changed per session in the Web UI. |
| `DSH_TELEMETRY_DISABLED` | 1 | Any non-empty value turns off upstream's feedback-triggered OpenTelemetry upload. Delete the variable to restore the upstream default. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** deepseek, deepseek-harness, dsh, ai-agent, coding-agent · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/dsh-02-coding-agent-with-web-ui)
