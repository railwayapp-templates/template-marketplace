# Deploy Mission Control on Railway

Self-hosted control plane for AI agents: tasks, runs, costs, approvals

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mission-control-2)

## About

[Mission Control](https://github.com/builderz-labs/mission-control) is a self-hosted control plane for operating AI agents. Dispatch tasks, inspect runs, review failures, track token spend and coordinate agent runtimes (OpenClaw, Claude Code, Codex, CrewAI, LangGraph and others) from one dashboard backed by SQLite.

This template runs the official Mission Control image as a single service:

- Mission Control (ghcr.io/builderz-labs/mission-control:2.3) on port 3000 with a public domain
- A persistent volume at /app/.data for the SQLite database, generated secrets and backups
- A generated admin password (AUTH_PASS), seeded on first start, so the setup wizard is already closed when the domain goes live
- Host allowlist limited to your Railway domain, secure cookies and HSTS

**After deploy:**

1. Open the service Variables tab and copy AUTH_PASS (username: AUTH_USER, default admin).
2. Sign in at https://YOUR-RAILWAY-DOMAIN/login.
3. For headless access (agents, scripts, the MCP server), copy the API key from Settings and send it as the x-api-key header.
4. To connect an OpenClaw gateway, use the gateway settings on the login page or in Settings. Tasks, projects, agents, schedules, webhooks, alerts and cost tracking work without a gateway.
5. Using a custom domain? Add it to MC_ALLOWED_HOSTS, or requests to it get 403.
6. Changing AUTH_PASS later does not rotate the existing admin; change the password in the app instead.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mission Control | `ghcr.io/builderz-labs/mission-control:2.3` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port Mission Control listens on; the public domain targets it. |
| `AUTH_PASS` | - | Generated admin password, seeded on first start. Log in with AUTH_USER and this value. |
| `AUTH_USER` | (secret) | Admin username seeded on first start. |
| `MC_ENABLE_HSTS` | 1 | Sends HSTS headers (Railway domains are HTTPS). |
| `MC_ALLOWED_HOSTS` | - | Hosts allowed to reach the app (it rejects every other Host header in production). Add your custom domain here. |
| `MC_COOKIE_SECURE` | 1 | Session cookies are sent over HTTPS only. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/mission-control-2)
