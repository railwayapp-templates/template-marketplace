# Deploy Twenty vs Attio on Railway

Open-source Twenty CRM compared with Attio

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-twenty-crm-attio-alternative)

## About

This template runs Twenty, the AGPL-licensed open-source CRM, on Railway with a worker, Postgres 16 and Redis 8.2. It is for teams weighing Attio's managed polish against owning their CRM data, schema and API, then extending it in code.

Twenty keeps CRM data in your own Postgres, not a vendor's. This template runs four services: the Twenty server and web app on port 3000, a worker for email and calendar sync, workflows and webhooks, Postgres 16 and Redis 8.2, both with volumes.

Railway handles the domain, TLS and service wiring, so you skip compose files and manual environment setup. Your team still owns backups, upgrades and the Google or Microsoft OAuth credentials that aren't included by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.10@sha256:47670742d7924adbcdb404d1288b6327815b23141969c0939b8e5d61f78c2634` | Database |
| twenty-worker | `twentycrm/twenty:v2.48.0@sha256:43fab4bffacdcd63ff3c9257b7f8985a4424d81e9eb43982b9c16a841d555e52` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16.15@sha256:34c3e49e7ed2aaef6c575fb23bb37b878007e97752d3bf27ccb550046f893ca7` | Database |
| twenty | `twentycrm/twenty:v2.48.0@sha256:43fab4bffacdcd63ff3c9257b7f8985a4424d81e9eb43982b9c16a841d555e52` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private host of Redis. |
| `REDISPORT` | Redis | 6379 | Redis port. |
| `REDISUSER` | Redis | default | Redis user. |
| `REDIS_URL` | Redis | - | Private connection URL used by Twenty. |
| `REDISPASSWORD` | Redis | (secret) | Redis password. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated per deploy. |
| `REDIS_URL` | twenty-worker | - | Redis connection; the worker pulls jobs from these queues. |
| `APP_SECRET` | twenty-worker | (secret) | Same signing secret as the server (reference). |
| `SERVER_URL` | twenty-worker | - | Public URL of the Twenty server, used in emails and links. |
| `STORAGE_TYPE` | twenty-worker | local | File storage backend (local). |
| `ENCRYPTION_KEY` | twenty-worker | - | Same encryption key as the server (reference). |
| `PG_DATABASE_URL` | twenty-worker | - | Postgres connection from the Postgres service. |
| `DISABLE_DB_MIGRATIONS` | twenty-worker | true | true: migrations run on the server, not the worker. |
| `DISABLE_CRON_JOBS_REGISTRATION` | twenty-worker | true | true: crons are registered by the server. |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Twenty. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated per deploy. |
| `PORT` | twenty | 3000 | Port Railway routes the public domain to (3000). |
| `NODE_PORT` | twenty | 3000 | Port the Twenty server listens on (3000). |
| `REDIS_URL` | twenty | - | Redis connection for cache and job queues. |
| `APP_SECRET` | twenty | (secret) | Signs logins and sessions, generated per deploy; keep it stable. |
| `SERVER_URL` | twenty | - | Public HTTPS URL of Twenty; used in links, OAuth callbacks and the web app. |
| `STORAGE_TYPE` | twenty | local | File storage backend; local keeps files on the server volume. |
| `ENCRYPTION_KEY` | twenty | - | Encrypts stored credentials at rest, generated per deploy; never change it. |
| `PG_DATABASE_URL` | twenty | - | Postgres connection from the Postgres service. |
| `DISABLE_DB_MIGRATIONS` | twenty | false | false: the server creates and upgrades the database on boot. |
| `DISABLE_CRON_JOBS_REGISTRATION` | twenty | false | false: the server registers background cron jobs on boot. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH --maxmemory-policy noeviction --bind '* -::*'"`
- **Volume:** `/data`
- **Start command:** `/app/entrypoint.sh yarn worker:prod`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/packages/twenty-server/.local-storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-twenty-crm-attio-alternative)
