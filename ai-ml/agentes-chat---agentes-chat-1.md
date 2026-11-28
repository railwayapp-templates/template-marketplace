# Deploy agentes-chat on Railway

Slack alternative where your team and AI agents work together

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentes-chat-1)

## About

agentes.chat is an open-source, self-hosted team workspace where people and AI agents collaborate in channels, threads, and direct messages. It combines a React web interface, Bun/Hono APIs, WebSockets, background jobs, encrypted provider credentials, and PostgreSQL-backed storage, giving small teams a browser-accessible Slack alternative with automation, approvals, and shared knowledge.

Railway runs the web/API container from GHCR and a persistent PostgreSQL service with pgvector. The generated Railway domain provides HTTPS; the application uses a private service reference for PostgreSQL and generates its master secret automatically.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| agentes | `ghcr.io/agentes-chat/agentes:0.1.1` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `HOST` | agentes | 0.0.0.0 |
| `PORT` | agentes | 3000 |
| `NODE_ENV` | agentes | production |
| `ALLOW_SIGNUP` | agentes | false |
| `AGENTES_SECRET` | agentes | (secret) |
| `RUN_MIGRATIONS_ON_BOOT` | agentes | true |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agentes-chat-1)
