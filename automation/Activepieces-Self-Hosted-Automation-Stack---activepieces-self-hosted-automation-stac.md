# Deploy Activepieces Self-Hosted Automation Stack on Railway

Open-source Zapier & Make alternative with Postgres & Redis queue mode.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/activepieces-self-hosted-automation-stac)

## About

> **Transparency Notice:** Maintained by [TCO Audit](https://tcoaudit.com/tco-calculator).

Deploy a production-ready, self-hosted **Activepieces** workflow automation stack on Railway backed by PostgreSQL and Redis queue mode. Replace per-task SaaS automation platforms like Zapier and Make with unlimited workflows, 200+ native integrations, and predictable infrastructure costs.

Hosting Activepieces in Redis queue mode gives your team a fast visual workflow builder, webhook receiver, and background job execution engine with persistent PostgreSQL state. Everything is pre-wired with Railway internal references and auto-generated cryptographic secrets so you can launch in one click with zero manual configuration.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| activepieces | `activepieces/activepieces:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `AP_REDIS_URL` | activepieces | - | Connection URL for the attached Railway Redis instance used for job queues. |
| `AP_JWT_SECRET` | activepieces | (secret) | Auto-generated 32-character secret for signing Activepieces authentication JWTs. |
| `AP_QUEUE_MODE` | activepieces | REDIS | Queue backend mode for Activepieces workflow execution (REDIS). |
| `AP_FRONTEND_URL` | activepieces | - | Public HTTPS URL of the Activepieces web app, auto-populated from Railway domain. |
| `AP_POSTGRES_URL` | activepieces | - | Connection URL for the attached Railway PostgreSQL database. |
| `AP_ENCRYPTION_KEY` | activepieces | - | Auto-generated 32-character key used to encrypt stored connection credentials. |
| `AP_EXECUTION_MODE` | activepieces | UNSANDBOXED | Code piece execution mode for container environments without privileged sandboxing (UNSANDBOXED). |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/activepieces-self-hosted-automation-stac)
