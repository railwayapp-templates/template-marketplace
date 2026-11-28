# Deploy Docmost on Railway

Self-hosted Confluence alternative with real-time collaborative editing.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docmost-1)

## About

Looking to **deploy Docmost on Railway**? Docmost is an open-source collaborative wiki and documentation platform — a self-hosted alternative to Notion and Confluence. With real-time editing, nested pages, multiple workspaces, and granular permissions, Docmost gives your team full control over its knowledge base without vendor lock-in or per-seat SaaS pricing.

Docmost is free and open-source under AGPL-3.0, giving you complete flexibility with zero per-seat pricing. This Railway template provisions all three required services automatically — the Docmost app, PostgreSQL for data storage, and Redis for real-time collaboration — so you get a fully working self-hosted wiki in minutes. Railway gives every new user a $5 free trial when signing up with GitHub, enough to run Docmost free for about a month before committing to a paid plan.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| docmost-railway-template | [Amritasha/docmost-railway-template](https://github.com/Amritasha/docmost-railway-template) | Web service |
| Redis | `redis:8.2.1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `APP_URL` | docmost-railway-template | - | App URL |
| `NODE_ENV` | docmost-railway-template | production | Runs Docmost in production mode — enables caching and disables debug output. |
| `REDIS_URL` | docmost-railway-template | - | Redis URL |
| `APP_SECRET` | docmost-railway-template | (secret) | Super secret api key |
| `DATABASE_URL` | docmost-railway-template | - | Database url for postgres |
| `REDISHOST` | Redis | - | Redis hostname on Railway’s private network. Keeps traffic inside the project. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis username. Defaults to the built-in "default" user. |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Redis password, mirrored from REDIS_PASSWORD for clients that expect this name. |
| `REDIS_PASSWORD` | Redis | (secret) | Password protecting this Redis instance. Generated once at deploy; never set it by hand. |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health/live`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data/storage`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`

**Category:** CMS · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/docmost-1)
