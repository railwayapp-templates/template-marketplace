# Deploy Intentsky Shopping on Railway

A free commerce engine for Projects built on Intentsky and other apps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/intentsky-shopping)

## About

A free and ready to play commerce engine for Projects built on [Intentsky](https://intentsky.com) and for any standalone app in need of an headless shop.

The template creates three services and a volume:

| Service | Source | Notes |
|---|---|---|
| `shopping` | Intentsky Shopping | Medusa API + admin at `/app`, health at `/health`, port 9000 |
| `Postgres` | Railway Postgres | `DATABASE_URL` is wired automatically |
| `Redis` | Railway Redis | `REDIS_URL` is wired automatically (`?family=0` for the IPv6 private network) |
| volume | mounted at `/app/.medusa/server/static` | uploaded media, unless `S3_*` is set |

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| shopping | [intentsky/shopping](https://github.com/intentsky/shopping) | Web service |
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | shopping | 9000 | Port |
| `NODE_ENV` | shopping | production | environment |
| `REDIS_URL` | shopping | - | (auto with IPv6 private network) |
| `S3_BUCKET` | shopping | - | media in S3/R2 instead of the volume |
| `EMAIL_FROM` | shopping | - | sent from (noreply@...) |
| `JWT_SECRET` | shopping | (secret) | (auto) |
| `OWNER_EMAIL` | shopping | - | Receives a notification for every new inquiry |
| `S3_ENDPOINT` | shopping | - | media in S3/R2 instead of the volume |
| `S3_FILE_URL` | shopping | - | media in S3/R2 instead of the volume |
| `DATABASE_URL` | shopping | - | (auto) |
| `IP_HASH_SALT` | shopping | - | (auto) |
| `COOKIE_SECRET` | shopping | (secret) | (auto) |
| `OWNER_WHATSAPP` | shopping | - | Digits only with country code, for the WhatsApp link in confirmation emails |
| `RESEND_API_KEY` | shopping | (secret) | Without it inquiries are saved, not mailed |
| `STRIPE_API_KEY` | shopping | (secret) | To enable card payments; empty = quote-only |
| `S3_ACCESS_KEY_ID` | shopping | - | media in S3/R2 instead of the volume |
| `INTENTSKY_API_URL` | shopping | https://api.intentsky.com | Intentsky API endpoint |
| `SHOPPING_CURRENCY` | shopping | eur | Initial setting |
| `MEDUSA_ADMIN_EMAIL` | shopping | - | Admin login email for /app |
| `MEDUSA_BACKEND_URL` | shopping | - | URL |
| `MEDUSA_WORKER_MODE` | shopping | shared | shared = API + background jobs in one process (default). server/worker to split |
| `SHOPPING_COUNTRIES` | shopping | it,de,fr,es,nl,be,at,pt,ie | First Region of an empty database (default main EU markets) |
| `SHOPPING_BRAND_NAME` | shopping | - | Store identity |
| `SHOPPING_REF_PREFIX` | shopping | - | prefix of inquiry references (default `INQ`) |
| `INTENTSKY_PROJECT_ID` | shopping | - | From Intentsky → Project → Shopping |
| `S3_SECRET_ACCESS_KEY` | shopping | (secret) | media in S3/R2 instead of the volume |
| `MEDUSA_ADMIN_PASSWORD` | shopping | (secret) | Admin password (change it after the first login) |
| `STRIPE_WEBHOOK_SECRET` | shopping | (secret) | To enable card payments; empty = quote-only |
| `INTENTSKY_CONNECT_TOKEN` | shopping | (secret) | From Intentsky → Project → Shopping (shown once) |
| `SHOPPING_STOREFRONT_URL` | shopping | - | Shop's website url, e.g. https://shop.intentsky.com |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.medusa/server/static`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** TypeScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/intentsky-shopping)
