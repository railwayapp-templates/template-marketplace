# Deploy chatwoot on Railway

Self-host Chatwoot with PostgreSQL, Valkey, and persistent storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chatwoot-6)

## About

Deploy Chatwoot Community Edition with Rails, Sidekiq, PostgreSQL 16 with pgvector, and Valkey.

Railway provides an HTTPS domain for the web app. PostgreSQL and Valkey use the private network. The template generates credentials per installation and creates persistent volumes for attachments and service data.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Valkey | `valkey/valkey:latest` | Database |
| Postgres | `pgvector/pgvector:pg16` | Database |
| Chatwoot-App | [kaleldias/chatwoot-railway](https://github.com/kaleldias/chatwoot-railway) (branch: main) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `VALKEY_PORT` | Valkey | 6379 |
| `VALKEY_USER` | Valkey | (secret) |
| `VALKEY_PASSWORD` | Valkey | (secret) |
| `POSTGRES_DB` | Postgres | chatwoot |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `PORT` | Chatwoot-App | 8080 |
| `NODE_ENV` | Chatwoot-App | production |
| `RAILS_ENV` | Chatwoot-App | production |
| `SECRET_KEY_BASE` | Chatwoot-App | (secret) |
| `INSTALLATION_ENV` | Chatwoot-App | docker |
| `ACTIVE_STORAGE_SERVICE` | Chatwoot-App | local |

## Configuration

- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh valkey-server --port ${VALKEY_PORT} --requirepass ${VALKEY_PASSWORD}"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/chatwoot-6)
