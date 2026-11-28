# Deploy agentes.chat on Railway

Self-hosted Slack where your team and AI agents share channels.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentes)

## About

agentes.chat is a self-hosted, open-source Slack alternative where your team and AI agents work in the same channels. Agents are real members — they run in a computer, call their own tools, and answer in threads next to their human teammates. AGPL-3.0, no license key, no per-seat fee.

Hosting agentes.chat takes two services. The app is one Bun process that serves the web app, the API, WebSockets, and the background workers on port `3000`, with health at `/api/health`. PostgreSQL with the pgvector extension stores everything: channels, messages, accounts, and the embeddings the first migration creates. Uploaded files live on a volume at `/data/files`. Sign-in, links, and origin checks derive from the public URL, so the deploy needs its exact address. The first account created becomes the owner and sign-up closes after it; each organization then adds its own model provider keys in Settings, so the server itself holds no AI credentials.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agentes-chat | `ghcr.io/agentes-chat/agentes:0.1.10` | Web service |
| pgvector | `pgvector/pgvector:0.8.7-pg18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NODE_ENV` | agentes-chat | production | Required. Production runtime mode. |
| `FILES_DIR` | agentes-chat | /data/files | Required. Uploads directory - attach the volume here. |
| `TELEMETRY` | agentes-chat | on | Optional.Off = Stops the daily anonymous usage report to telemetry.agentes.chat. |
| `PUBLIC_URL` | agentes-chat | - | Required. Exact public origin - sign-in cookies, links, and origin checks derive from it. |
| `DATABASE_URL` | agentes-chat | - | Required. PostgreSQL with pgvector, over the private network. |
| `AGENTES_SECRET` | agentes-chat | (secret) | Required. Master secret, equivalent to `openssl rand -base64 48`. Back it up - changing it makes stored provider keys unreadable. |
| `POSTGRES_DB` | pgvector | agentes | Required. Database name. |
| `POSTGRES_USER` | pgvector | (secret) | Required. Database user. |
| `POSTGRES_PASSWORD` | pgvector | (secret) | Required. Database password - referenced by the app's DATABASE_URL. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/files`
- **Volume:** `/var/lib/postgresql`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agentes)
