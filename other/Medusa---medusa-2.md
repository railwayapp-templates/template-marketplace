# Deploy Medusa on Railway

Medusa v2 commerce: admin, worker, Next.js storefront, Postgres, Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/medusa-2)

## About

Medusa is an open-source commerce platform, often used as a self-hosted Shopify alternative. It gives you a headless commerce API (products, carts, orders, payments, customers, multi-region pricing) and an admin dashboard, and the Next.js Starter Storefront gives you a complete shop front on top of it.

A production Medusa install is more than one server. It needs PostgreSQL, Redis for events, workflows and locks, a worker process for background jobs, storage for product images, and a storefront built with a publishable API key that only exists after the backend has run once. It also needs an admin account: Medusa has no sign-up page for the admin, so someone has to create the first user from the command line.

This template sets all of that up in one deploy. The Medusa server, a separate Medusa worker, the storefront, PostgreSQL, Redis and a Railway Bucket are wired over the private network. The admin user and the storefront's publishable key are created on first start, and a demo store is loaded so the shop works the moment the deploy finishes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Storefront | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/medusa/storefront) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.12` | Database |
| Medusa | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/medusa/backend) | Web service |
| Medusa Worker | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/medusa/backend) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Storefront | 8000 | Port the storefront listens on |
| `REVALIDATE_SECRET` | Storefront | (secret) | Secret for on-demand revalidation (generated) |
| `MEDUSA_BACKEND_URL` | Storefront | - | Medusa over the private network (auto-configured) |
| `NEXT_PUBLIC_BASE_URL` | Storefront | - | Public URL of the storefront (auto-configured) |
| `MEDUSA_MEDIA_HOSTNAME` | Storefront | - | Host that serves product images, allowed for image optimization (auto-configured) |
| `NEXT_PUBLIC_STRIPE_KEY` | Storefront | - | Optional Stripe publishable key for card payments (the backend also needs the Stripe module) |
| `NEXT_PUBLIC_DEFAULT_REGION` | Storefront | de | Country code shown when the visitor's country has no region (must be in one of your regions; the demo region covers gb, de, dk, se, fr, es, it) |
| `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` | Storefront | - | Publishable API key, compiled into the build at start (auto-configured) |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `PORT` | Medusa | 9000 | Port Medusa listens on |
| `AUTH_CORS` | Medusa | - | Origins allowed to call the auth API (admin and storefront) |
| `REDIS_URL` | Medusa | - | Redis over the private network: events, workflows and locks shared with the worker (auto-configured) |
| `S3_BUCKET` | Medusa | - | Bucket for product images and uploads (auto-configured) |
| `S3_REGION` | Medusa | - | Bucket region (auto-configured) |
| `ADMIN_CORS` | Medusa | - | Origins allowed to call the admin API (the dashboard on this service) |
| `JWT_SECRET` | Medusa | (secret) | Signs login tokens (generated) |
| `STORE_CORS` | Medusa | - | Origins allowed to call the store API (the storefront). Add more comma-separated origins for other frontends |
| `S3_ENDPOINT` | Medusa | - | Bucket S3 endpoint (auto-configured) |
| `DATABASE_URL` | Medusa | - | Postgres over the private network (auto-configured) |
| `NODE_OPTIONS` | Medusa | --max-old-space-size=2048 | Node heap limit in MB |
| `COOKIE_SECRET` | Medusa | (secret) | Signs session cookies (generated) |
| `SEED_DEMO_DATA` | Medusa | true | Load the demo store (Europe region, shipping, 4 products) when the database is empty. Set to false before the first deploy for an empty store |
| `S3_ACCESS_KEY_ID` | Medusa | - | Bucket access key (auto-configured) |
| `MEDUSA_ADMIN_EMAIL` | Medusa | - | Email of the admin account, created on first start. You log in to the admin dashboard at /app with it |
| `MEDUSA_BACKEND_URL` | Medusa | - | Public URL of this service, used in file links (auto-configured) |
| `MEDUSA_WORKER_MODE` | Medusa | server | This service handles HTTP requests only; background jobs run in the Medusa Worker service |
| `S3_FORCE_PATH_STYLE` | Medusa | false | Use path-style bucket URLs. Leave false for Railway buckets |
| `S3_SECRET_ACCESS_KEY` | Medusa | (secret) | Bucket secret key (auto-configured) |
| `MEDUSA_ADMIN_PASSWORD` | Medusa | (secret) | Admin password (generated). Read it here after deploy. Changing it later does not change the existing account; use the admin's password reset or invite a new user |
| `MEDUSA_PUBLISHABLE_KEY` | Medusa | - | Publishable API key used by the storefront (generated). Set up automatically on start; the storefront is built with the same value |
| `REDIS_URL` | Medusa Worker | - | Same as the Medusa service (auto-configured) |
| `S3_BUCKET` | Medusa Worker | - | Same as the Medusa service (auto-configured) |
| `S3_REGION` | Medusa Worker | - | Same as the Medusa service (auto-configured) |
| `JWT_SECRET` | Medusa Worker | (secret) | Same as the Medusa service (auto-configured) |
| `S3_ENDPOINT` | Medusa Worker | - | Same as the Medusa service (auto-configured) |
| `DATABASE_URL` | Medusa Worker | - | Same as the Medusa service (auto-configured) |
| `NODE_OPTIONS` | Medusa Worker | --max-old-space-size=2048 | Node heap limit in MB |
| `COOKIE_SECRET` | Medusa Worker | (secret) | Same as the Medusa service (auto-configured) |
| `S3_ACCESS_KEY_ID` | Medusa Worker | - | Same as the Medusa service (auto-configured) |
| `MEDUSA_SERVER_URL` | Medusa Worker | - | The worker waits until this server is healthy (migrations done) before starting |
| `MEDUSA_BACKEND_URL` | Medusa Worker | - | Same as the Medusa service (auto-configured) |
| `MEDUSA_WORKER_MODE` | Medusa Worker | worker | Runs background jobs, subscribers and scheduled jobs; no HTTP traffic |
| `S3_FORCE_PATH_STYLE` | Medusa Worker | - | Same as the Medusa service (auto-configured) |
| `DISABLE_MEDUSA_ADMIN` | Medusa Worker | true | The admin dashboard is served by the Medusa service |
| `S3_SECRET_ACCESS_KEY` | Medusa Worker | (secret) | Same as the Medusa service (auto-configured) |

## Configuration

- **Healthcheck:** `/api/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/health`

**Category:** Other · **Languages:** TypeScript, Shell, Dockerfile, Python, JavaScript

[View on Railway →](https://railway.com/deploy/medusa-2)
