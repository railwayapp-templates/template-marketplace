# Deploy Postiz on Railway

Self-host Postiz: schedule 30+ platforms. No per-channel fees

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postiz-social-scheduler)

## About

![Postiz social media scheduling dashboard](https://repository-images.githubusercontent.com/664013991/8b16b484-683a-4ed9-a132-6d070704cc12)

Postiz is the open-source social media scheduler with **44k+ GitHub stars** that publishes to
30+ platforms from one dashboard: X, Instagram, LinkedIn, Facebook, TikTok, YouTube, Reddit,
Threads, Bluesky, Mastodon, Pinterest, Discord, and more. You get a visual calendar, AI-assisted
content, team collaboration, analytics, a public REST API, and an MCP endpoint for AI agents,
with zero per-channel fees.

This template runs the **current Postiz release with the Temporal server it needs** already
wired in, next to PostgreSQL and Redis. Self-host for about $20–30/month on Railway, versus Buffer
from $5 per channel per month or Hootsuite from $69 per month.

---

Postiz (GitHub: gitroomhq/postiz-app) is an AGPL-3.0 social media scheduling platform and a
self-hosted alternative to Buffer, Hypefury, and Hootsuite. Without a Stripe key configured, a
self-hosted instance has no plan limits.

Since v2.12, Postiz needs a **Temporal** server to run scheduled posts. Without one, the login
page loads but the backend never starts, so nobody can sign up. The official Docker Compose file
adds Temporal with its own PostgreSQL and Elasticsearch. This template keeps it lighter: Temporal
shares the Postgres service and skips Elasticsearch.

**Bring your own platform keys.** Networks such as X, LinkedIn, Facebook, and TikTok need API
credentials from their developer portals, and some require app review. Plan time for this step.

Typical cost: **about $20–30/month**. In our idle test the four services used about 2 GB of RAM and
0.3 vCPU. Eight channels on Buffer Essentials cost $40/month; on Postiz, extra channels are free.
With only a few channels, Buffer can be cheaper.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Postiz | `ghcr.io/gitroomhq/postiz-app` | Web service |
| Redis | `redis:8.2.1` | Database |
| Temporal | `temporalio/auto-setup:1.28.1` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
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
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `DB` | Temporal | postgres12 | Temporal database driver |
| `DB_PORT` | Temporal | 5432 | Postgres port |
| `BIND_ON_IP` | Temporal | 0.0.0.0 | Listen on all interfaces so Postiz can connect privately |
| `POSTGRES_PWD` | Temporal | - | Postgres password |
| `POSTGRES_USER` | Temporal | (secret) | Postgres user |
| `POSTGRES_SEEDS` | Temporal | - | Postgres private host |
| `TEMPORAL_ADDRESS` | Temporal | 127.0.0.1:7233 | Address used by the setup script inside the container |
| `TEMPORAL_BROADCAST_ADDRESS` | Temporal | 127.0.0.1 | Address Temporal advertises to its own single-node cluster |
| `SKIP_ADD_CUSTOM_SEARCH_ATTRIBUTES` | Temporal | true | Leaves room for the search attributes Postiz registers |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/uploads`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/postiz-social-scheduler)
