# Deploy Heym AI Agent Runtime Platform on Railway

Self-hosted platform to build, run and observe AI agents & workflows

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/heym-ai-workflows)

## About

[Heym](https://github.com/heymrun/heym) is a self-hosted runtime and platform for building, orchestrating, running, observing and evaluating **agentic systems**. Visually compose AI agents and deterministic workflows (or generate them with AI), connect any LLM, tools, MCP servers, company knowledge and internal APIs, then operate them with approval checkpoints, retries, traces and evals — all on your own infrastructure.

This template deploys:

| Service | Purpose |
|---|---|
| **heym** | Official `ghcr.io/heymrun/heym` release image: FastAPI backend + Vue frontend in one container (port 4017). Runs database migrations automatically on boot. Persistent volume at `/app/data` for uploaded files and plugins |
| **Postgres** | Workflow definitions, runs, credentials (encrypted), users |

Generated per deployment: `SECRET_KEY` (sessions/JWT) and `ENCRYPTION_KEY` (encrypts stored credentials — never change it after first boot). `BACKEND_WORKERS` is set to 2 to keep memory reasonable; raise it for heavy workloads.

**After deploy:**
1. Open the generated domain and **register your account** (sign-up is open on a fresh instance).
2. Add your LLM provider credentials (OpenAI, Anthropic, Gemini, OpenRouter, Ollama…) in Credentials.
3. Build a workflow on the canvas or generate one with AI, then deploy it as an API endpoint, chat, schedule or webhook.
4. Optional hardening: set `ALLOW_REGISTER=false` on the heym service once your team has signed up, and `HEYM_ADMIN_EMAILS` to your admin address(es).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| heym | `ghcr.io/heymrun/heym:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | - | Name of the default database created on first boot. |
| `DATABASE_URL` | Postgres | - | Postgres connection string over the private network. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser name created on first boot. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated on first deploy. |
| `PORT` | heym | - | Port the Heym server listens on (4017). |
| `SECRET_KEY` | heym | (secret) | Session and JWT signing key, generated per deployment. |
| `DATABASE_URL` | heym | - | Async Postgres connection string pointing at the Postgres service. |
| `FRONTEND_URL` | heym | - | Public URL of this Heym service. |
| `ENCRYPTION_KEY` | heym | - | Key that encrypts stored credentials. Generated once; never change it after first boot. |
| `BACKEND_WORKERS` | heym | - | Number of API worker processes. Raise for heavier workloads. |
| `FILE_STORAGE_DIR` | heym | - | Directory for uploaded files, on the attached volume. |
| `HEYM_PLUGINS_DIR` | heym | - | Directory for installed plugins, on the attached volume. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/heym-ai-workflows)
