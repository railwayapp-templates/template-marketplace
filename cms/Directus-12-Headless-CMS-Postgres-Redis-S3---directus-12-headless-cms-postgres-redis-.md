# Deploy Directus 12 Headless CMS (Postgres, Redis, S3) on Railway

Headless CMS and data platform: REST and GraphQL APIs, Studio, S3 files.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/directus-12-headless-cms-postgres-redis-)

## About

Directus turns a SQL database into REST and GraphQL APIs with a visual Studio for content, files, users and automations. This community template runs the official Directus 12 image with PostgreSQL (PostGIS), Redis and a Railway Bucket for files, a pinned version and an administrator created for you before the instance goes public.

Directus is a single Node.js service on top of a SQL database. In production it needs a stable `SECRET`, persistent file storage, a cache shared by replicas and a first administrator. Directus 12 lets the first visitor of a fresh instance create that administrator through its onboarding screen; this template creates it during the first start, with a generated password, before the public port opens. Uploads and installed extensions go to a Railway Bucket, so the Directus service keeps no local state: redeploys lose nothing and replicas work. Postgres includes PostGIS, so geometry fields and map layouts work.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Directus | [baranberkay96/directus-railway](https://github.com/baranberkay96/directus-railway) (branch: main) (root: /services/directus) | Web service |
| Postgres | `postgis/postgis:18-3.7@sha256:c5d1ba4292ff7b4471ff41cd515c677633797b72cdd2a7bb691cadaab91f1a1f` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by Directus. |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `HOST` | Directus | :: | Listen address. :: accepts IPv4 and IPv6 (Railway private network). |
| `PORT` | Directus | 8055 | HTTP port of the Directus API and Studio (public domain target and healthcheck). |
| `REDIS` | Directus | - | Redis for cache, rate limits and multi-replica sync (family=0: IPv4 or IPv6). |
| `SECRET` | Directus | (secret) | Signs access tokens and sessions. Changing it signs everyone out. |
| `DB_CLIENT` | Directus | pg | Database driver (PostgreSQL). |
| `LOG_STYLE` | Directus | raw | JSON logs (Railway parses levels and fields). |
| `PUBLIC_URL` | Directus | - | Public URL of this instance (links, OAuth, e-mails). Change it when you add a custom domain. |
| `ADMIN_EMAIL` | Directus | admin@example.com | E-mail (login) of the first administrator, created on the first start. Change it here before deploying or later in the Studio. |
| `CACHE_STORE` | Directus | redis | Cache backend shared by all replicas. |
| `CACHE_ENABLED` | Directus | true | Cache API responses in Redis. |
| `ADMIN_PASSWORD` | Directus | (secret) | Password of the first administrator (8-256 chars). Generated; read it here to log in. |
| `IP_TRUST_PROXY` | Directus | true | Trust Railway's proxy for client IPs (rate limits, activity log). |
| `STORAGE_S3_KEY` | Directus | - | Railway Bucket access key. |
| `CACHE_AUTO_PURGE` | Directus | true | Clear cached responses when content changes. |
| `STORAGE_LOCATIONS` | Directus | s3 | File storage location name (uploads go to the Railway Bucket). |
| `STORAGE_S3_BUCKET` | Directus | - | Railway Bucket name. |
| `STORAGE_S3_DRIVER` | Directus | s3 | S3 storage driver. |
| `STORAGE_S3_REGION` | Directus | - | Railway Bucket region. |
| `STORAGE_S3_SECRET` | Directus | (secret) | Railway Bucket secret key. |
| `WEBSOCKETS_ENABLED` | Directus | true | Realtime (WebSockets) API and live collaboration. |
| `EXTENSIONS_LOCATION` | Directus | s3 | Keep installed extensions in the Bucket so they survive redeploys. |
| `STORAGE_S3_ENDPOINT` | Directus | - | Railway Bucket S3 endpoint. |
| `DB_CONNECTION_STRING` | Directus | - | PostgreSQL connection over the private network. Tables are installed and migrated on start. |
| `SESSION_COOKIE_SECURE` | Directus | true | Studio session cookie only over HTTPS. |
| `SYNCHRONIZATION_STORE` | Directus | redis | Coordinates schedules, locks and WebSockets across replicas. |
| `REFRESH_TOKEN_COOKIE_SECURE` | Directus | (secret) | Refresh token cookie only over HTTPS. |
| `STORAGE_S3_FORCE_PATH_STYLE` | Directus | false | Railway Buckets use virtual-hosted-style URLs. |
| `DIRECTUS_RESET_ADMIN_PASSWORD` | Directus | (secret) | true = on the next start, set the password of ADMIN_EMAIL to ADMIN_PASSWORD. Set back to false afterwards. |
| `POSTGRES_DB` | Postgres | railway | Database created on the first start. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Directus. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated). |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/server/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS · **Tags:** directus, headless-cms, cms, graphql, rest-api · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/directus-12-headless-cms-postgres-redis-)
