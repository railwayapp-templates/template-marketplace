# Deploy Evolution API on Railway

Evolution API v2 for WhatsApp, with sessions that survive restarts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=evolution)

[Evolution API](https://github.com/EvolutionAPI/evolution-api) is an open-source REST API for WhatsApp: pair a number by QR code, then send and receive messages, media and group events over HTTP and webhooks. This template runs the official v2 release with Postgres and Redis, set up so a paired number stays paired through restarts and redeploys.

The stack is three services: Evolution API, Postgres and Redis. Only Evolution API has a public URL.

- **Paired numbers survive restarts.** Evolution API keeps the instance credentials in Postgres and WhatsApp's encryption keys in Redis. If Redis loses its data, messages can fail to decrypt and the number may need pairing again. Here Redis writes every change to a volume and never evicts keys, and the API doesn't start until Redis answers.
- **Database and Redis stay private.** Neither has a public proxy. They are reachable only from your project's private network.
- **A pinned release.** Evolution API v2.3.8 in an image built once per release, with fixed Postgres and Redis versions, so a redeploy never pulls in an untested upgrade.
- **Starts in the right order.** The API waits for Postgres, applies its migrations, waits for Redis, then starts. If the API process dies it is restarted in place.
- **No default key.** The upstream image contains a public default API key. This template generates a private one and refuses to start if the key is empty or the default.
- **Fits a small plan.** Tested with every service limited to 0.5 GB: the API used about 250 MB with one instance, Postgres 80 MB and Redis 20 MB. Usage grows with the number of paired numbers and their traffic.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Evolution API | `ghcr.io/two-workspaces/evolution:98eea9e` | Web service |
| Redis | `redis:8.12.0-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | evolution | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `PORT` | Evolution API | 8080 | Port the API listens on and Railway routes to. |
| `SERVER_URL` | Evolution API | - | Public URL of this service. Wired automatically. |
| `CACHE_REDIS_URI` | Evolution API | - | Redis over the private network. It holds WhatsApp's encryption keys. Keep family=0: Railway's private network is IPv6. |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Your API key. Send it in the apikey header and use it to sign in at /manager. |
| `MESSAGE_RETENTION_DAYS` | Evolution API | - | Optional. Delete saved messages older than this many days. Empty keeps them for good. |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Postgres over the private network. Wired automatically. |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated Redis password |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/evolution/instances`
- **Start command:** `/bin/sh -c "D=${RAILWAY_VOLUME_MOUNT_PATH:-/data}; test -z $RAILWAY_VOLUME_MOUNT_PATH && echo 'WARNING: Redis has no volume, so WhatsApp keys are lost on every restart. Add a volume at /data to this service.'; rm -rf $D/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --appendfsync everysec --save '' --maxmemory-policy noeviction --dir $D"`
- **Volume:** `/data`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution)
