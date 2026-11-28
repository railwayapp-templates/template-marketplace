# Deploy Paperclip - AI Agent Company on Railway

Open-source control plane for AI agents. Includes managed Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperclip-ai-agent-company)

## About

Paperclip is an open-source AI agent orchestration platform for building and running autonomous agent companies. Define roles, assign tasks, set budgets and heartbeats, and let AI agents handle the execution. Connect Claude, Gemini, or OpenAI-compatible agents to a structured org chart, task queue, and governance layer.

Paperclip needs a persistent server, a PostgreSQL database, and a public HTTPS URL for agent heartbeats and the web UI. This template wires all three automatically: a managed Railway Postgres database is pre-connected via `DATABASE_URL`, a volume is mounted at `/paperclip` for persistent config and storage, and the public Railway domain is injected at deploy time. There's no setup page or config file to edit. The bootstrap admin invite URL appears in the service logs, and sign-up closes automatically once your admin account is created.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| paperclip | [alphasecio/paperclip](https://github.com/alphasecio/paperclip) (root: /railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `PORT` | paperclip | 3100 | Paperclip port |
| `DATABASE_URL` | paperclip | - | Postgres database URL |
| `DO_NOT_TRACK` | paperclip | 1 | Do not track |
| `GEMINI_API_KEY` | paperclip | (secret) | Gemini API key |
| `OPENAI_API_KEY` | paperclip | (secret) | OpenAI API key |
| `ANTHROPIC_API_KEY` | paperclip | (secret) | Anthropic API key |
| `BETTER_AUTH_SECRET` | paperclip | (secret) | BetterAuth secret |
| `PAPERCLIP_PUBLIC_URL` | paperclip | - | Paperclip public URL |
| `PAPERCLIP_AGENT_JWT_SECRET` | paperclip | (secret) | Paperclip agent JWT secret |
| `PAPERCLIP_TELEMETRY_DISABLED` | paperclip | 1 | Paperclip telemetry |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/paperclip`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/paperclip-ai-agent-company)
