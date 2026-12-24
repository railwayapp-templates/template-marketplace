# Deploy Postiz on Railway

Self-host Postiz — schedule 30+ platforms, no per-channel fees

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postiz-scheduler)

## About

![Postiz calendar and scheduling dashboard](https://repository-images.githubusercontent.com/664013991/8b16b484-683a-4ed9-a132-6d070704cc12)

Deploy Postiz with the part most self-hosted installs miss: a working **Temporal** server. Postiz
is an open-source social media scheduler (AGPL-3.0, 44k+ GitHub stars) for planning, writing, and
publishing posts to 30+ platforms from one calendar.

Since v2.12, a plain "Postiz + Postgres + Redis" setup shows a login page but its backend never
starts. This template adds Temporal and wires it up for you, for about $20–30/month on Railway with
no per-channel fees.

---

Running Postiz yourself used to mean three containers. Version 2.12 moved all scheduling to
Temporal, a workflow engine that keeps track of each job and retries it when a step fails. The
official Docker Compose file now adds Temporal, a second PostgreSQL, and Elasticsearch.

This template takes a smaller route. Temporal can keep its search data in PostgreSQL, so it shares
the Postgres service with Postiz, and **no Elasticsearch is needed**. That means four services to
run and pay for.

**Social platforms need your own API keys.** Postiz does not ship with keys for X, LinkedIn,
Facebook, TikTok, and similar networks. You create a developer app on each one, and some networks
review apps before they can post publicly.

Typical cost: **about $20–30/month**. The four services used about 2 GB of RAM and 0.3 vCPU in our
idle test, and most of that was Postiz itself. Buffer starts at $5 per channel per month on yearly
billing, so it can be cheaper for a handful of channels.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.1` | Database |
| Postiz | `ghcr.io/gitroomhq/postiz-app` | Web service |
| Temporal | `temporalio/auto-setup:1.28.1` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `PORT` | Postiz | 3000 | - |
| `RUN_CRON` | Postiz | true | - |
| `IS_GENERAL` | Postiz | true | - |
| `JWT_SECRET` | Postiz | (secret) | - |
| `NOT_SECURED` | Postiz | true | - |
| `STORAGE_PROVIDER` | Postiz | local | - |
| `TEMPORAL_ADDRESS` | Postiz | - | Private address of the Temporal server Postiz uses to schedule posts |
| `UPLOAD_DIRECTORY` | Postiz | /uploads | - |
| `BACKEND_INTERNAL_URL` | Postiz | http://localhost:3000 | - |
| `DISABLE_REGISTRATION` | Postiz | false | - |
| `NEXT_PUBLIC_UPLOAD_DIRECTORY` | Postiz | /uploads | - |
| `DB` | Temporal | postgres12 | Temporal database driver |
| `DB_PORT` | Temporal | 5432 | Postgres port |
| `BIND_ON_IP` | Temporal | 0.0.0.0 | Listen on all interfaces so Postiz can connect privately |
| `POSTGRES_PWD` | Temporal | - | Postgres password |
| `POSTGRES_USER` | Temporal | (secret) | Postgres user |
| `POSTGRES_SEEDS` | Temporal | - | Postgres private host |
| `TEMPORAL_ADDRESS` | Temporal | 127.0.0.1:7233 | Address used by the setup script inside the container |
| `TEMPORAL_BROADCAST_ADDRESS` | Temporal | 127.0.0.1 | Address Temporal advertises to its own single-node cluster |
| `SKIP_ADD_CUSTOM_SEARCH_ATTRIBUTES` | Temporal | true | Leaves room for the search attributes Postiz registers |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/uploads`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/postiz-scheduler)
