# Deploy Baserow on Railway

No-code database and app builder on Postgres, admin created on boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/baserow-database)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/baserow-database?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=baserow-database)

[Baserow](https://baserow.io/) is an open-source no-code database and app builder, the self-hosted alternative to Airtable. Teams build tables with linked records, formulas, files and many views (grid, gallery, form, kanban, calendar), automate with webhooks and a full REST API, and publish simple apps on top. This template runs Baserow 2.4.1 from the official image on its own Postgres 17 and Redis, creates the admin account on first boot and closes public sign-up.

The stack is three services: Baserow, Postgres and Redis.

- **Upstream's image, pinned.** Baserow runs the official all-in-one `baserow/baserow` image at a fixed release (2.4.1), not `latest`. A thin wrapper ([source](https://github.com/two-workspaces/baserow)) adds one start script and a seed script, nothing else.
- **Admin on first boot, sign-up closed.** Migrations run first, then the admin is created from `BASEROW_ADMIN_EMAIL` and the generated `BASEROW_ADMIN_PASSWORD` and new sign-ups are switched off, so your public URL never offers an open registration page. Invite teammates from the workspace, or turn sign-ups back on in the Admin settings.
- **External Postgres and Redis.** The bundled database and Redis are off. Your data lives in a dedicated Postgres 17 service and the job queue in Redis, both on the private network only.
- **Sized for Railway.** The image runs in its minimal mode (one combined Celery worker) with two web workers, which keeps the stack at about 1.6 GB of RAM when idle (Baserow 1.5 GB, Postgres 100 MB, Redis 15 MB). That is above the Free plan's limit, so use Hobby or higher.
- **Files on a volume.** Uploaded files and images are stored on a volume at `/baserow/data` and served from your domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.3-alpine` | Database |
| Baserow | [two-workspaces/baserow](https://github.com/two-workspaces/baserow) | Web service |
| Postgres | `postgres:17.11-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated Redis password |
| `PORT` | Baserow | 80 | HTTP port - leave as is. |
| `REDIS_URL` | Baserow | - | Redis connection for Celery, cache and real-time updates (private network) |
| `SECRET_KEY` | Baserow | (secret) | Django secret key. Changing it signs everyone out. |
| `DATABASE_URL` | Baserow | - | Postgres connection (private network) |
| `BASEROW_PUBLIC_URL` | Baserow | - | Public URL of Baserow. Change it when you add a custom domain. |
| `BASEROW_ADMIN_EMAIL` | Baserow | - | Email of the admin account, created on the first boot. You sign in with it. |
| `BASEROW_RUN_MINIMAL` | Baserow | yes | Runs one combined Celery worker instead of three to save memory. Set to empty for busy teams. |
| `BASEROW_ADMIN_PASSWORD` | Baserow | (secret) | Admin password, generated at deploy time and used on the first boot only. Change it in Baserow afterwards (My settings, Password). |
| `BASEROW_CADDY_ADDRESSES` | Baserow | :80 | Address the bundled Caddy listens on - leave as is. |
| `BASEROW_JWT_SIGNING_KEY` | Baserow | - | Signs login tokens. Changing it signs everyone out. |
| `BASEROW_EXTRA_PUBLIC_URLS` | Baserow | http://healthcheck.railway.app | Lets Railway's healthcheck reach the Baserow API instead of the published-sites router - leave as is (add more URLs comma-separated). |
| `BASEROW_AMOUNT_OF_GUNICORN_WORKERS` | Baserow | 2 | Backend web workers. Raise it for many concurrent users. |
| `POSTGRES_DB` | Postgres | baserow | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |

## Configuration

- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD"`
- **Healthcheck:** `/api/_health/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/baserow/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/baserow-database)
