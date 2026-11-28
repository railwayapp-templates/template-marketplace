# Deploy flowcomments-template on Railway

One-click self-host Instagram comment-to-DM with Postgres + Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/flowcomments-template)

## About

Flowcomments is source-available Instagram comment and DM automation. Deploy the self-host core on Railway in one click: web app, background worker, PostgreSQL, and Redis.

This template provisions:

- **App** — Next.js + Prisma, built from the GitHub Dockerfile (web + worker in one service)
- **PostgreSQL** — managed database (`DATABASE_URL`)
- **Redis** — managed queue for automations (`REDIS_URL`)

On first boot the container runs `prisma migrate deploy`, starts the web server, and starts the worker when `REDIS_URL` is set.

Public networking and a healthcheck on `/api/health` are included. After deploy, complete the setup wizard and point the Meta webhook at your Railway domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| flowcomments | [NathanConde-dev/flowcomments](https://github.com/NathanConde-dev/flowcomments) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `RUN_WORKER` | flowcomments | true |
| `SESSION_SECRET` | flowcomments | (secret) |
| `ENABLE_SELF_UPDATE` | flowcomments | false |
| `FLOWCOMMENTS_TELEMETRY` | flowcomments | true |
| `FLOWCOMMENTS_UPLOAD_DIR` | flowcomments | /app/data/uploads |
| `FLOWCOMMENTS_UPDATE_REPO` | flowcomments | NathanConde-dev/flowcomments |
| `FLOWCOMMENTS_CONTROL_PLANE_URL` | flowcomments | https://flowcomments.com |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `REDISPORT` | Redis | 6379 |
| `REDISUSER` | Redis | default |
| `REDISPASSWORD` | Redis | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data/uploads`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Automation · **Languages:** TypeScript, JavaScript, CSS, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/flowcomments-template)
