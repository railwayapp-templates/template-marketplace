# Deploy Mem0 (w/ Dashboard) on Railway

Self-hosted Mem0 memory layer for AI agents, with dashboard and pgvector

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mem0-w-dashboard)

## About

Mem0 is a long term memory layer for AI agents and assistants. It reads a
conversation, decides what is worth keeping, and stores it as searchable facts
so your agent remembers a user across sessions instead of starting cold every
time.

This template runs the self hosted mem0 server together with its web dashboard,
so memories are something you can browse, search and delete by hand rather than
only reach through code.

Three services deploy together: the API server, the web dashboard, and Postgres
with the vector extension. Memories and their change history sit on persistent
volumes, so redeploys do not lose anything.

Authentication is on from the first request. The first visit to the dashboard
shows a setup form, and the account you create there becomes the only admin.
Registration closes the instant it exists, so a public URL is not an open door.
From there you issue API keys for your agents and revoke them when a key leaks.

The images are built from a pinned mem0 release rather than pulled from Docker
Hub, because mem0's own published server image is built for arm64 only and
cannot run on Railway's hardware at all. These images also run database
migrations at boot and answer on both IPv4 and IPv6, two things Railway needs
and the upstream image does not do.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mem0 | `ghcr.io/hmseeb/mem0-api:2.2.1-r1` | Web service |
| pgvector | `pgvector/pgvector:pg17` | Database |
| dashboard | `ghcr.io/hmseeb/mem0-dashboard:2.2.1-r1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | mem0 | 8000 | Port the API listens on |
| `JWT_SECRET` | mem0 | (secret) | Signing key for login sessions, generated per deploy |
| `APP_DB_NAME` | mem0 | postgres | Database holding accounts and API keys |
| `POSTGRES_DB` | mem0 | - | Database name |
| `DASHBOARD_URL` | mem0 | - | Address the dashboard is served from, used as the allowed browser origin |
| `POSTGRES_HOST` | mem0 | - | Private hostname of the database service |
| `POSTGRES_PORT` | mem0 | 5432 | Database port |
| `POSTGRES_USER` | mem0 | (secret) | Database username |
| `MEM0_TELEMETRY` | mem0 | true | Anonymous usage events to mem0. Set to false to opt out. |
| `OPENAI_API_KEY` | mem0 | (secret) | Your OpenAI API key. Memories are extracted and embedded through it. |
| `HISTORY_DB_PATH` | mem0 | /app/history/history.db | Memory change history file, on the volume |
| `POSTGRES_PASSWORD` | mem0 | (secret) | Database password |
| `MEM0_DEFAULT_LLM_MODEL` | mem0 | gpt-5-mini | Model used to extract memories from conversations |
| `POSTGRES_COLLECTION_NAME` | mem0 | memories | Table holding memory vectors |
| `MEM0_DEFAULT_EMBEDDER_MODEL` | mem0 | text-embedding-3-small | Model used to embed memories for search |
| `POSTGRES_DB` | pgvector | postgres | Database name |
| `POSTGRES_USER` | pgvector | (secret) | Database username |
| `POSTGRES_PASSWORD` | pgvector | (secret) | Database password, generated per deploy |
| `PORT` | dashboard | 3000 | Port the dashboard listens on |
| `API_INTERNAL_URL` | dashboard | - | Private address of the API, used for server side calls |
| `NEXT_PUBLIC_API_URL` | dashboard | - | Public address of the API, used by the browser |
| `NEXT_PUBLIC_INSTANCE_NAME` | dashboard | Mem0 | Name shown in the dashboard header |

## Configuration

- **Healthcheck:** `/auth/setup-status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/history`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/mem0-w-dashboard)
