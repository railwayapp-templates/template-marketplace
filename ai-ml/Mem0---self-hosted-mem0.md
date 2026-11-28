# Deploy Mem0 on Railway

Self-hosted Mem0: long-term memory API for AI agents, with a dashboard.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-mem0)

## About

![Mem0, the memory layer for AI agents](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/mem0.png)

Mem0 is the open-source memory layer for AI agents, with **67,000+ GitHub stars**. It extracts facts from conversations, stores them as searchable memories and returns the relevant ones on the next request, so your agents remember users across sessions. This template self-hosts the Mem0 REST API and its web dashboard on Railway, with Postgres as the vector store and history on a persistent volume. Mem0's hosted Pro plan is $249/month, and the $19 Starter plan caps you at 5,000 retrievals. Self-hosted Mem0 has no request caps and costs about $5–10/month plus your model API usage.

---

Agents forget everything between sessions unless something stores what matters. Mem0 does that job: it runs an LLM over each conversation to pull out durable facts ("prefers dark mode", "allergic to peanuts"), embeds them, and lets you search them by user, agent or session. Running it yourself means a Python API server, a vector database, an embedding model, migrations, a dashboard, and HTTPS for the clients that call it.

On Railway, the API, dashboard and Postgres start together, connected through private networking and reference variables. HTTPS is automatic for both public services, a JWT secret is generated for dashboard sessions, CORS is preset to your dashboard domain, and telemetry is off. Memories stay in your own Postgres, never in a third-party memory service.

**An LLM key is required.** Mem0 uses a model for fact extraction (default `gpt-5-mini`) and embeddings (default `text-embedding-3-small`), so the deploy form asks for `OPENAI_API_KEY`. You can point `OPENAI_BASE_URL` at any OpenAI-compatible endpoint, or switch to Anthropic or Google in the dashboard.

Typical cost: **~$5–10/month** on Railway for the three services, plus model usage, which is usually cents per thousand memories with small models. Mem0's hosted Starter plan is $19/month and Pro is $249/month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mem0-api | [gridalpha/mem0-railway](https://github.com/gridalpha/mem0-railway) | Web service |
| mem0-dashboard | [gridalpha/mem0-railway](https://github.com/gridalpha/mem0-railway) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | mem0-api | 8000 | HTTP port uvicorn listens on |
| `MEM0_REF` | mem0-api | v2.0.19 | mem0ai/mem0 release tag to build |
| `JWT_SECRET` | mem0-api | (secret) | Signs dashboard session tokens |
| `APP_DB_NAME` | mem0-api | mem0_app | Database for users, keys, settings |
| `POSTGRES_DB` | mem0-api | - | Database holding the vector store |
| `DASHBOARD_URL` | mem0-api | - | CORS allow-list origin |
| `POSTGRES_HOST` | mem0-api | - | Private database hostname |
| `POSTGRES_PORT` | mem0-api | - | Database port |
| `POSTGRES_USER` | mem0-api | (secret) | Database user |
| `MEM0_TELEMETRY` | mem0-api | false | Anonymous install telemetry, off |
| `OPENAI_API_KEY` | mem0-api | (secret) | Required: extraction and embedding credential |
| `HISTORY_DB_PATH` | mem0-api | /app/history/history.db | Memory history file on the volume |
| `OPENAI_BASE_URL` | mem0-api | - | Optional: any OpenAI-compatible endpoint |
| `POSTGRES_PASSWORD` | mem0-api | (secret) | Database password |
| `MEM0_DEFAULT_LLM_MODEL` | mem0-api | gpt-5-mini | Default fact-extraction model |
| `POSTGRES_COLLECTION_NAME` | mem0-api | memories | pgvector table name |
| `REQUEST_LOG_RETENTION_DAYS` | mem0-api | 30 | Days of request log to keep when pruning |
| `MEM0_DEFAULT_EMBEDDER_MODEL` | mem0-api | text-embedding-3-small | Default embedding model |
| `PORT` | mem0-dashboard | 3000 | HTTP port the Next.js server listens on |
| `MEM0_REF` | mem0-dashboard | v2.0.19 | mem0ai/mem0 release tag to build |
| `DASHBOARD_URL` | mem0-dashboard | - | Own public origin, sets cookie security |
| `API_INTERNAL_URL` | mem0-dashboard | - | API address for server-side calls |
| `NEXT_PUBLIC_API_URL` | mem0-dashboard | - | API origin the browser calls |
| `NEXT_PUBLIC_INSTANCE_NAME` | mem0-dashboard | Mem0 | Name shown in the dashboard header |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password |

## Configuration

- **Healthcheck:** `/docs`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/history`
- **Healthcheck:** `/api/health`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile, Python

[View on Railway →](https://railway.com/deploy/self-hosted-mem0)
