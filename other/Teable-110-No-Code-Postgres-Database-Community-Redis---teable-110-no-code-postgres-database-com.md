# Deploy Teable 1.10 No-Code Postgres Database (Community, Redis) on Railway

Airtable-style spreadsheet UI on PostgreSQL, community edition.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/teable-110-no-code-postgres-database-com)

## About

Teable is a no-code database with a spreadsheet interface built directly on PostgreSQL: grid, form, kanban, gallery and calendar views, formulas, real-time collaboration and an API, while your data stays in real Postgres tables. This template runs the Teable 1.10 community edition with PostgreSQL 18 and Redis.

Teable runs as one container that serves the web app, the API and a plugin server. Its records are ordinary PostgreSQL tables, so they stay queryable with SQL; Redis holds sessions, cache and background queues, and uploaded attachments are kept on a volume. This is the layout of upstream's standalone Docker setup.

Teable makes the first account that signs up the instance administrator. This template registers that account from your variables the moment the API is up, before the public URL serves visitors, and then closes public sign-up. It uses the AGPL community image, which contains no enterprise code.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Teable | [baranberkay96/teable-railway](https://github.com/baranberkay96/teable-railway) (branch: main) (root: /services/teable) | Web service |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Teable | 3000 | Port Teable listens on. |
| `SECRET_KEY` | Teable | (secret) | Root secret; session, JWT and encryption keys are derived from it. Do not change after first use. |
| `ADMIN_EMAIL` | Teable | - | E-mail of the first account, which becomes the instance admin. |
| `PUBLIC_ORIGIN` | Teable | - | Public URL. Change it when you add a custom domain. |
| `ADMIN_PASSWORD` | Teable | (secret) | Password of the first account (8+ chars, a letter and a digit). Change it in the app later. |
| `BACKEND_MAIL_HOST` | Teable | - | Optional SMTP host for invitations and notifications (outbound SMTP needs Railway Pro). |
| `BACKEND_MAIL_PORT` | Teable | - | Optional SMTP port. |
| `BACKEND_MAIL_SECURE` | Teable | - | true for implicit TLS (465). |
| `BACKEND_MAIL_SENDER` | Teable | - | Sender address. |
| `PRISMA_DATABASE_URL` | Teable | - | PostgreSQL connection string (private network). |
| `BACKEND_CACHE_PROVIDER` | Teable | redis | Cache, sessions and queues in Redis. |
| `BACKEND_MAIL_AUTH_PASS` | Teable | - | SMTP password. |
| `BACKEND_MAIL_AUTH_USER` | Teable | (secret) | SMTP user name. |
| `TEABLE_DISALLOW_SIGNUP` | Teable | true | true: close public sign-up after the first admin is created. false: leave it open. |
| `BACKEND_CACHE_REDIS_URI` | Teable | - | Redis connection string (dual-stack lookup). |
| `BACKEND_MAIL_SENDER_NAME` | Teable | Teable | Sender name. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by Baserow (cache, websockets, Celery broker). |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Baserow. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.assets`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Tags:** teable, airtable-alternative, no-code, spreadsheet, database · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/teable-110-no-code-postgres-database-com)
