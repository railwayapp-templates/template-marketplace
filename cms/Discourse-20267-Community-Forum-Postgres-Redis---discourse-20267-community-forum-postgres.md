# Deploy Discourse 2026.7 Community Forum (Postgres, Redis) on Railway

Community forum with private Postgres, Redis and automatic admin login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/discourse-20267-community-forum-postgres)

## About

Discourse is an open-source community forum with searchable topics, categories,
chat and moderation tools. This community package runs the Discourse application
and Sidekiq together, with private PostgreSQL and Redis services. It creates the
first administrator before opening the forum, and keeps uploads and database
contents on separate persistent volumes.

The app service uses Discourse's prebuilt `discourse/discourse:2026.7.6` image,
pinned by digest. nginx fronts the Rails application server; Sidekiq handles
background jobs in the same container so it can access the upload volume.
PostgreSQL includes hstore, pg_trgm and pgvector. Redis has authentication and
append-only persistence. Discourse describes its prebuilt image as experimental:
the supported upstream installation is its Docker launcher, which cannot run
inside a normal Railway service. Test this community deployment for your needs
and take backups before updates. Configure SMTP before inviting members; Railway
permits outbound SMTP on Pro.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | [baranberkay96/discourse-railway](https://github.com/baranberkay96/discourse-railway) (branch: main) (root: /services/postgres) | Database |
| Redis | `redis:8.2@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Discourse | [baranberkay96/discourse-railway](https://github.com/baranberkay96/discourse-railway) (branch: main) (root: /services/discourse) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | discourse | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `PORT` | Discourse | 80 | nginx and Railway healthcheck port; fixed by the startup wrapper |
| `UNICORN_WORKERS` | Discourse | 1 | Web workers (1–4); raise memory before increasing |
| `UNICORN_SIDEKIQS` | Discourse | 1 | Background Sidekiq processes (1–2), sharing the app volume |
| `DISCOURSE_DB_HOST` | Discourse | - | Private Postgres hostname |
| `DISCOURSE_DB_NAME` | Discourse | - | Discourse database |
| `DISCOURSE_DB_PORT` | Discourse | - | Postgres port |
| `DISCOURSE_HOSTNAME` | Discourse | - | Public forum hostname without https://; update when adding a custom domain |
| `DISCOURSE_REDIS_HOST` | Discourse | - | Private Redis hostname |
| `DISCOURSE_REDIS_PORT` | Discourse | - | Redis port |
| `DISCOURSE_ADMIN_EMAIL` | Discourse | admin@example.com | Initial owner email; change this to your own address before deploying |
| `DISCOURSE_DB_PASSWORD` | Discourse | (secret) | Generated database password |
| `DISCOURSE_DB_USERNAME` | Discourse | (secret) | Postgres username |
| `DISCOURSE_ADMIN_PASSWORD` | Discourse | (secret) | Generated first-owner password; existing users are preserved on redeploy |
| `DISCOURSE_REDIS_PASSWORD` | Discourse | (secret) | Generated Redis password |
| `DISCOURSE_SECRET_KEY_BASE` | Discourse | (secret) | Stable generated signing secret for application sessions |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'rmdir /data/lost+found 2>/dev/null || true; exec docker-entrypoint.sh redis-server --bind "0.0.0.0" "::" --protected-mode yes --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Healthcheck:** `/srv/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/shared`

**Category:** CMS · **Tags:** discourse, forum, community, postgres, redis · **Languages:** Ruby, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/discourse-20267-community-forum-postgres)
