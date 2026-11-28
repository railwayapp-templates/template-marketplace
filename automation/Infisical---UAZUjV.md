# Deploy Infisical on Railway

[2026-11-04] Infisical v0.167.6. BREAKING: Mongo to Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/UAZUjV)

## About

Infisical is the open source secret management platform that teams use to centralize their secrets like API keys, database credentials, and configurations.

this template deploys everything necessary to run a infisical instance (mongodb and redis) and connects everything.
After it's deployed, you'll need to create an account using the e-mail method at the Infisical UI available at the default deploy URL.

If you need to configure integrations and everything else, here is the .env.example
https://github.com/Infisical/infisical/blob/main/.env.example

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.3` | Database |
| infisical-backend | `infisical/infisical:v0.167.6` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private host |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Default redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Alias |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password |
| `REDIS_PUBLIC_URL` | Redis | - | Public connection URL |
| `REDIS_PRIVATE_URL` | Redis | - | Private connection URL |
| `PORT` | infisical-backend | 8080 | Listen port |
| `NODE_ENV` | infisical-backend | production | Node environment |
| `SITE_URL` | infisical-backend | - | Public URL of this deployment |
| `MONGO_URL` | infisical-backend | - | Unused since the upstream migration; safe to delete |
| `REDIS_URL` | infisical-backend | - | Redis connection URL |
| `AUTH_SECRET` | infisical-backend | (secret) | Auth secret |
| `ENCRYPTION_KEY` | infisical-backend | - | 16-byte hex encryption key |
| `MONGO_PASSWORD` | infisical-backend | (secret) | Unused since the upstream migration; safe to delete |
| `MONGO_USERNAME` | infisical-backend | (secret) | Unused since the upstream migration; safe to delete |
| `DB_CONNECTION_URI` | infisical-backend | - | PostgreSQL connection URI |
| `POSTGRES_DB` | Postgres | railway | Default db name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Default user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public connection URL |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/UAZUjV)
