# Deploy agenticos on Railway

AI agent platform for your company's AI teammates on your own servers

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agenticos-1)

## About

AgenticOS is a self-hosted platform for building, running, and governing AI agents. It provides a web console, shared conversations, retrieval-augmented knowledge, MCP integrations, budgets, approvals, and audit history. Teams keep their data and provider credentials under their own control while configuring reusable agents through a browser-based workspace.

Railway runs the AgenticOS console and API from pinned GHCR images, with PostgreSQL and Redis as private supporting services. Railway provides managed networking, public HTTPS domains, persistent volumes, and straightforward environment-variable wiring between services.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | `ghcr.io/vstorm-co/agenticos-backend:1.89.1` | Web service |
| frontend | `ghcr.io/vstorm-co/agenticos-frontend:1.89.1` | Web service |
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | app | 8000 |
| `DEBUG` | app | false |
| `API_KEY` | app | (secret) |
| `REDIS_DB` | app | 0 |
| `TIMEZONE` | app | UTC |
| `LOG_LEVEL` | app | INFO |
| `SECRET_KEY` | app | (secret) |
| `ENVIRONMENT` | app | production |
| `PROJECT_NAME` | app | agenticos |
| `POSTGRES_USER` | app | (secret) |
| `ADMIN_PASSWORD` | app | (secret) |
| `ADMIN_USERNAME` | app | (secret) |
| `API_KEY_HEADER` | app | (secret) |
| `REDIS_PASSWORD` | app | (secret) |
| `POSTGRES_PASSWORD` | app | (secret) |
| `PORT` | frontend | 3000 |
| `NODE_ENV` | frontend | production |
| `DIAGNOSTICS_ENABLED` | frontend | false |
| `CHAT_MAX_UPLOAD_SIZE_MB` | frontend | 10 |
| `SESSION_COOKIE_NAMESPACE` | frontend | agenticos |
| `REDISPORT` | Redis | 6379 |
| `REDISUSER` | Redis | default |
| `REDISPASSWORD` | Redis | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/media`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agenticos-1)
