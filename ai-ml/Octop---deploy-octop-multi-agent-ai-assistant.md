# Deploy Octop on Railway

Tencent's multi-user, multi-agent AI assistant with Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-octop-multi-agent-ai-assistant)

## About

Octop is TencentCloud's MIT-licensed, self-hosted AI assistant for multiple users and agents, running in one process.

Octop is MIT-licensed open-source software from TencentCloud, and running it yourself means your accounts, agent workspaces, knowledge base documents and conversation memory stay on infrastructure you control.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Octop | `ghcr.io/onepush-dev/octop:1.0.3b1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | Postgres | - | Private connection URL (postgres user, postgres database) that Octop references |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated password for the postgres superuser |
| `OCTOP_CORS_ORIGINS` | Octop | - | Allowed CORS origin for the dashboard and API; defaults to this service's public HTTPS domain |
| `OCTOP_DATABASE_URL` | Octop | - | Postgres connection string for Octop's control plane and agent memory (references the Postgres service) |
| `OCTOP_DEFAULT_PASSWORD` | Octop | (secret) | Generated first-boot password for the admin user (letters + digits); only used on first start |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/.octop`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-octop-multi-agent-ai-assistant)
