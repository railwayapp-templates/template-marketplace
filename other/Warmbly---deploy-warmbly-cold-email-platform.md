# Deploy Warmbly on Railway

Open-source cold email and mailbox warmup platform, self-hosted

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-warmbly-cold-email-platform)

## About

This template deploys the open-source Warmbly cold email platform with campaigns, a unified inbox, and mailbox warmup, all running on infrastructure you control.

Warmbly is open-source cold email and mailbox warmup software released under the Apache-2.0 license, and this template runs it on Railway as a set of eight services you own.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| realtime | `ghcr.io/onepush-dev/warmbly-realtime:0.6.72` | Web service |
| web | `ghcr.io/onepush-dev/warmbly-web:0.6.72` | Web service |
| Redis | `redis:8.2` | Database |
| admin | `ghcr.io/onepush-dev/warmbly-admin:0.6.72` | Web service |
| NATS | `nats:2.10.29-alpine` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| tracking | `ghcr.io/onepush-dev/warmbly-tracking:0.6.72` | Web service |
| Warmbly | `ghcr.io/onepush-dev/warmbly-core:0.6.72` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PHX_HOST` | realtime | - | Public hostname of the realtime service |
| `REDIS_URL` | realtime | - | Redis URL for the realtime event bridge |
| `JWT_SECRET` | realtime | (secret) | Must equal Warmbly AUTH_SECRET so session tokens validate |
| `DATABASE_URL` | realtime | - | Postgres connection string used to validate API keys |
| `SECRET_KEY_BASE` | realtime | (secret) | Phoenix secret (shared with Warmbly SECRET_KEY_BASE) |
| `CHECK_ORIGIN_HOSTS` | realtime | - | Origins allowed to open websockets (dashboard and admin panel) |
| `WEBSOCKET_URL` | web | - | Realtime websocket URL, added to the dashboard CSP |
| `WARMBLY_API_URL` | web | - | Public API URL the dashboard calls |
| `WARMBLY_APP_URL` | web | - | Public URL of this dashboard |
| `REDISHOST` | Redis | - | Private hostname of Redis |
| `REDIS_URL` | Redis | - | Full Redis connection URL |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password |
| `WARMBLY_API_URL` | admin | - | Public API URL the admin panel calls |
| `WARMBLY_DASHBOARD_URL` | admin | - | Public dashboard URL linked from the admin panel |
| `DATABASE_URL` | Postgres | - | Full Postgres connection URL (database postgres) |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated Postgres superuser password |
| `NATS_URL` | tracking | - | NATS address tracking events are published to |
| `INTERNAL_API_TOKEN` | tracking | (secret) | Internal token shared with the Warmbly API |
| `BACKEND_INTERNAL_URL` | tracking | - | Private URL of the Warmbly API for click-ticket lookups |
| `REDIS` | Warmbly | - | Redis URL for cache and the realtime event bridge |
| `APP_URL` | Warmbly | - | Public dashboard URL (web service), used in links and passkeys |
| `NATS_URL` | Warmbly | - | NATS JetStream event bus address on the private network |
| `PRIMARY_DB` | Warmbly | - | Postgres connection string (references the Postgres service) |
| `AUTH_SECRET` | Warmbly | (secret) | Generated JWT signing secret shared with realtime; keep it stable |
| `WEBSOCKET_URL` | Warmbly | - | Public websocket URL of the realtime service |
| `API_PUBLIC_URL` | Warmbly | - | Public API base URL of this service |
| `SECRET_KEY_BASE` | Warmbly | (secret) | Generated Phoenix secret shared with the realtime service |
| `TRACKING_DOMAIN` | Warmbly | - | Public host serving open and click tracking |
| `NODE_BROKER_TOKEN` | Warmbly | (secret) | Generated token the worker uses for key-broker calls to the API |
| `CORS_ALLOW_ORIGINS` | Warmbly | - | Browser origins allowed to call the API (dashboard and admin panel) |
| `INTERNAL_API_TOKEN` | Warmbly | (secret) | Generated token for internal calls from tracking and other services to the API |
| `BLOB_PUBLIC_BASE_URL` | Warmbly | - | Public base URL for served blobs (images, attachments) |
| `KMS_LOCAL_MASTER_KEY` | Warmbly | - | Generated local KMS master key (64 hex, converted to base64 at start); back it up, losing it is unrecoverable |
| `WARMBLY_ADMIN_PASSWORD` | Warmbly | (secret) | Generated password for the first owner account (hashed with argon2id at boot) |
| `WARMBLY_BOOTSTRAP_EMAIL` | Warmbly | - | Sign-in email of the first owner account, created on first boot |
| `CREDENTIALS_ENCRYPTION_KEY` | Warmbly | (secret) | Generated 64-hex key sealing mailbox credentials; back it up, losing it is unrecoverable |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `nats-server -a :: -js -sd /data -m 8222`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-warmbly-cold-email-platform)
