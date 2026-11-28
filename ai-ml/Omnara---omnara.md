# Deploy Omnara on Railway

Open-source managed agent platform: run AI agents on any model and machine

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/omnara)

## About

[Omnara](https://github.com/omnara-ai/omnara) is an open-source managed agent platform, a self-hostable alternative to Claude Managed Agents and OpenAI's Agents API. You launch agents through a REST API, a TypeScript SDK, a CLI or the dashboard, on any model you bring a key for, and they run commands on machines you connect: your laptop, a VM, or sandboxes from providers like E2B, Daytona and Modal.

Omnara is a control plane: an API, workers that run the agent loop, a maintenance process and a web dashboard, backed by Postgres, Redis and object storage. Every step of every agent is saved in Postgres, so agents pick up where they left off after a restart.

This template runs the whole control plane on Railway. The API, workers, maintenance and dashboard share one container (upstream's unmodified v0.2.26 images, behind one nginx), next to Postgres 18, Redis and a Railway bucket. The instance belongs to you alone: only the admin email you enter can create an account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:8.10.3` | Database |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| omnara | `ghcr.io/hmseeb/omnara-railway:0.2.26-r1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_URL` | redis | - | Connection string used by Omnara. |
| `REDIS_PASSWORD` | redis | (secret) | Redis password, generated per deploy. |
| `POSTGRES_DB` | postgres | railway | Database created on first boot. |
| `DATABASE_URL` | postgres | - | Connection string used by Omnara. |
| `POSTGRES_USER` | postgres | (secret) | Superuser created on first boot. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Superuser password, generated per deploy. |
| `PORT` | omnara | 8080 | Port nginx listens on and the public domain targets. |
| `EXA_API_KEY` | omnara | (secret) | Optional. Exa API key for the built-in web search tool (worker reads it from the environment). |
| `OMNARA_REDIS_URL` | omnara | - | Redis connection string. |
| `OMNARA_PUBLIC_URL` | omnara | - | Public origin. Change to https://your.domain after adding a custom domain. |
| `OMNARA_ADMIN_EMAIL` | omnara | - | Email you log in with. The admin account is created for it on first boot. Nobody else can sign up. |
| `OMNARA_DATABASE_URL` | omnara | - | Postgres connection string. |
| `OMNARA_ADMIN_PASSWORD` | omnara | (secret) | Your admin password, generated per deploy. Edit it and redeploy to change it (12+ characters with upper and lower case, a number and a symbol). |
| `OMNARA_BLOB_S3_BUCKET` | omnara | - | Bucket for attachments and tool outputs. |
| `OMNARA_BLOB_S3_REGION` | omnara | - | Bucket region. |
| `OMNARA_BLOB_S3_ENDPOINT` | omnara | - | Bucket endpoint. |
| `OMNARA_ENCRYPTION_KEY_HEX` | omnara | - | Encrypts stored secrets and provider keys. Changing it makes them unreadable. |
| `OMNARA_BLOB_S3_ACCESS_KEY_ID` | omnara | - | Bucket access key. |
| `OMNARA_SKILL_SIGNING_KEY_HEX` | omnara | - | Signs skill download links for machines. |
| `OMNARA_BLOB_S3_USE_PATH_STYLE` | omnara | 0 | Keep 0 for Railway buckets (virtual-host style only). |
| `OMNARA_BLOB_S3_SECRET_ACCESS_KEY` | omnara | (secret) | Bucket secret key. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf /data/lost+found && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/omnara)
