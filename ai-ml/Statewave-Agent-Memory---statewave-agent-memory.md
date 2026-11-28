# Deploy Statewave Agent Memory on Railway

Open-source memory runtime for AI agents + admin console, with pgvector

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/statewave-agent-memory)

## About

[Statewave](https://github.com/smaramwbc/statewave) is an open-source memory runtime for AI agents: it turns raw conversations ("episodes") into durable, provenance-tagged memories and builds reproducible, token-budgeted context for every agent call. It ships with an operator **admin console** for browsing subjects, memories and persona health.

This template deploys the complete Statewave stack, fully wired over Railway's private network:

| Service | Image | Purpose |
|---|---|---|
| **statewave-api** | `statewavedev/statewave` | FastAPI memory server (port 8100), runs DB migrations automatically on boot |
| **statewave-admin** | `statewavedev/statewave-admin` | Password-protected operator console (port 8080) |
| **pgvector** | `pgvector/pgvector:pg16` | PostgreSQL 16 + pgvector on a persistent volume |

All secrets are generated per deployment: the API key (`STATEWAVE_API_KEY`), the admin password (`ADMIN_PASSWORD`), session secret, admin master key and database password.

**After deploy:**
1. Open the **statewave-admin** domain and sign in with the `ADMIN_PASSWORD` value from the statewave-admin service's *Variables* tab.
2. Call the API from your agents at the **statewave-api** domain with header `X-API-Key: YOUR_STATEWAVE_API_KEY`.
3. Five demo agent personas are seeded automatically, so you can explore right away.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| statewave-api | `statewavedev/statewave:latest` | Web service |
| statewave-admin | `statewavedev/statewave-admin:latest` | Web service |
| pgvector | `pgvector/pgvector:pg16` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `STATEWAVE_API_KEY` | statewave-api | (secret) |
| `ADMIN_PASSWORD` | statewave-admin | (secret) |
| `STATEWAVE_API_KEY` | statewave-admin | (secret) |
| `ADMIN_SESSION_SECRET` | statewave-admin | (secret) |
| `POSTGRES_PASSWORD` | pgvector | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/statewave-agent-memory)
