# Deploy Paperclip on Railway

Open-source control plane for AI agent teams, with Railway Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperclip-3)

## About

Paperclip is an open-source control plane for teams of AI agents. You give agents goals, roles and tasks, set budgets and approval gates, and follow their work in one place. It runs coding agents such as Claude Code, Codex, OpenCode and Gemini CLI, and can also connect agents hosted elsewhere.

Hosting Paperclip means running its Node.js server and web UI, a PostgreSQL database, and persistent storage for its local secrets key, agent workspaces and backups. This template builds Paperclip 2026.1106.0 from the official image, pinned by digest, in authenticated public mode behind Railway HTTPS. A Railway PostgreSQL service is reached over the private network, and a volume at `/paperclip` holds the instance data. Session, agent-token and approval-signing secrets are generated at deploy time. The health check is `/api/health`. After the first deploy, you claim the instance with a one-time admin invite from the Railway CLI.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Paperclip | [aalfath/paperclipai-railway-template](https://github.com/aalfath/paperclipai-railway-template) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Paperclip | 3100 | Port Paperclip listens on; Railway's domain and health check use it. |
| `DATABASE_URL` | Paperclip | - | Private connection string of the Postgres service. Required in authenticated public mode. |
| `BETTER_AUTH_SECRET` | Paperclip | (secret) | Generated session-signing secret. Keep it unchanged after the first deploy. |
| `PAPERCLIP_PUBLIC_URL` | Paperclip | - | Public HTTPS URL used for sign-in, cookies, invites and allowed hostnames. |
| `PAPERCLIP_AGENT_JWT_SECRET` | Paperclip | (secret) | Generated secret for agent run tokens. Keep it unchanged after the first deploy. |
| `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET` | Paperclip | (secret) | Generated secret for signed tool-action approvals, independent of the session secret. |
| `POSTGRES_DB` | Postgres | railway | Database created on first start (Paperclip's data). |
| `DATABASE_URL` | Postgres | - | Private connection string for apps in this project. |
| `POSTGRES_USER` | Postgres | (secret) | Postgres user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated password for the Postgres user. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/paperclip`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/paperclip-3)
