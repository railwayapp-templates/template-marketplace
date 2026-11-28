# Deploy Memory on Railway

Deploy and Host Memory with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/memory)

## About

Memory is a self-hosted knowledge graph and memory service for AI agents and teams. This template provisions the full stack with Railway.

The template creates five services and a Railway bucket: Postgres with pgvector, xberg for document extraction, Zitadel for authentication, the Memory API/MCP server, and the Memory web UI. After deployment, a short one-time Zitadel bootstrap connects the server and web UI.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| xberg | `ghcr.io/xberg-io/xberg:1.3.0` | Worker |
| postgres | `pgvector/pgvector:pg18-trixie` | Database |
| zitadel | `ghcr.io/zitadel/zitadel:v4.17.3` | Web service |
| memory-web-ui | `ghcr.io/emergent-company/memory-web-ui:0.96.0` | Web service |
| memory-server | `ghcr.io/emergent-company/memory-server:0.96.0` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `ZITADEL_DATABASE_POSTGRES_USER_PASSWORD` | zitadel | (secret) |
| `ZITADEL_DATABASE_POSTGRES_USER_USERNAME` | zitadel | (secret) |
| `ZITADEL_DATABASE_POSTGRES_ADMIN_PASSWORD` | zitadel | (secret) |
| `ZITADEL_DATABASE_POSTGRES_ADMIN_USERNAME` | zitadel | (secret) |
| `ZITADEL_FIRSTINSTANCE_ORG_HUMAN_PASSWORD` | zitadel | (secret) |
| `ZITADEL_FIRSTINSTANCE_ORG_HUMAN_USERNAME` | zitadel | (secret) |
| `ZITADEL_DEFAULTINSTANCE_FEATURES_LOGINV2_REQUIRED` | zitadel | (secret) |
| `ZITADEL_FIRSTINSTANCE_ORG_MACHINE_MACHINE_USERNAME` | zitadel | (secret) |
| `ZITADEL_FIRSTINSTANCE_ORG_HUMAN_PASSWORDCHANGEREQUIRED` | zitadel | (secret) |
| `SESSION_SECRET` | memory-web-ui | (secret) |
| `SHARE_REF_SECRET` | memory-web-ui | (secret) |
| `SHARE_COOKIE_SECRET` | memory-web-ui | (secret) |
| `POSTGRES_USER` | memory-server | (secret) |
| `SHARE_REF_SECRET` | memory-server | (secret) |
| `POSTGRES_PASSWORD` | memory-server | (secret) |
| `STORAGE_SECRET_KEY` | memory-server | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/app/zitadel start-from-init --masterkeyFromEnv`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Healthcheck:** `/api/health`
- **Healthcheck:** `/ready`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/memory)
