# Deploy Chatwoot on Railway

Self-hosted Intercom alternative — live chat, email, Whatsapp & team inbox.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chatwoot-1)

## About

**Chatwoot** is an open-source customer support platform and self-hosted alternative to **Intercom** and **Zendesk**. Deploy Chatwoot on Railway to manage live chat, email, WhatsApp, Twitter, and Facebook conversations from a single team inbox — free to self-host, with full data ownership and no per-agent pricing.

Self-hosting Chatwoot requires three components: the **Rails web application**, a **Sidekiq background worker** for processing jobs, and supporting services — **PostgreSQL** for data storage and **Redis** for queues and real-time features. This Railway template bundles the web app and Sidekiq into a single container for simplicity. On first boot, database migrations run automatically. You set one variable — `SECRET_KEY_BASE` — and Chatwoot is ready to use. For production teams, adding SMTP credentials enables email notifications, invites, and password resets.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.1` | Database |
| chatwoot-railway-template | [Amritasha/chatwoot-railway-template](https://github.com/Amritasha/chatwoot-railway-template) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Redis hostname on Railway’s private network. Keeps traffic inside the project. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis username. Defaults to the built-in "default" user. |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Redis password, mirrored from REDIS_PASSWORD for clients that expect this name. |
| `REDIS_PASSWORD` | Redis | (secret) | Password protecting this Redis instance. Generated once at deploy; never set it by hand. |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `REDIS_URL` | chatwoot-railway-template | - | Connection string for the Redis service, used for background jobs and live chat websockets. Resolved over the private network. |
| `DATABASE_URL` | chatwoot-railway-template | - | Postgres connection string holding conversations, contacts and agents. Read from the Postgres service over the private network. |
| `FRONTEND_URL` | chatwoot-railway-template | - | Public base URL of your Chatwoot instance. Used in invitation emails and in the widget snippet you embed on your site. |
| `SECRET_KEY_BASE` | chatwoot-railway-template | (secret) | Rails secret used to sign sessions and encrypted cookies. Generated once at deploy; changing it logs everyone out. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`
- **Healthcheck:** `/api`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/chatwoot-1)
