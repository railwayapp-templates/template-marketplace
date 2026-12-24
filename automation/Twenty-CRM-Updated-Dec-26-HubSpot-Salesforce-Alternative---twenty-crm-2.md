# Deploy Twenty CRM [Updated Dec '26] (HubSpot & Salesforce Alternative) on Railway

Open-source HubSpot & Salesforce alternative CRM: worker, Postgres, files

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/twenty-crm-2)

## About

Twenty is the #1 open-source CRM: a modern Salesforce/HubSpot alternative with companies, people, opportunities, tasks, notes, workflows, custom objects and a REST/GraphQL API.

This template runs the official Twenty image **pinned by digest** (v2.73.0) as a server plus a background worker, with Postgres 17, Redis (persistent queue) and a Railway Storage Bucket for file attachments. Upgrades are tested from the previous release before each template update. It deploys with zero inputs: all secrets are generated.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.11@sha256:ff87138949ad9a46f32ff23bd6852b52ce024a13dffe9b4087be98292cdd3b4f` | Database |
| Twenty | `twentycrm/twenty:v2.73.0@sha256:89299bb3ae657a1569d8dff5845ebb2955086e9746d3352805b611ca5d6a22ed` | Web service |
| Twenty Worker | `twentycrm/twenty:v2.73.0@sha256:89299bb3ae657a1569d8dff5845ebb2955086e9746d3352805b611ca5d6a22ed` | Worker |
| Redis | `redis:8.6.8@sha256:8b30009c0de4fdb3fb67deb8afab050fe454e9b233c6a2c142ec34fcc51fa7f5` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `APP_SECRET` | Twenty | (secret) |
| `STORAGE_S3_SECRET_ACCESS_KEY` | Twenty | (secret) |
| `APP_SECRET` | Twenty Worker | (secret) |
| `STORAGE_S3_SECRET_ACCESS_KEY` | Twenty Worker | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c "export NODE_PORT=${PORT:-3000} STORAGE_TYPE=${STORAGE_TYPE:-s3} IS_MULTIWORKSPACE_ENABLED=${IS_MULTIWORKSPACE_ENABLED:-false} IS_WORKSPACE_CREATION_LIMITED_TO_SERVER_ADMINS=${IS_WORKSPACE_CREATION_LIMITED_TO_SERVER_ADMINS:-true} EMAIL_DRIVER=${EMAIL_DRIVER:-logger} EMAIL_FROM_ADDRESS=${EMAIL_FROM_ADDRESS:-noreply@example.com} EMAIL_FROM_NAME=\"${EMAIL_FROM_NAME:-Twenty CRM}\" TELEMETRY_ENABLED=${TELEMETRY_ENABLED:-false} DISABLE_DB_MIGRATIONS=${DISABLE_DB_MIGRATIONS:-false} DISABLE_CRON_JOBS_REGISTRATION=${DISABLE_CRON_JOBS_REGISTRATION:-false} NODE_OPTIONS=\"${NODE_OPTIONS:---max-old-space-size=1536}\"; exec /app/entrypoint.sh node dist/main"`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "export STORAGE_TYPE=${STORAGE_TYPE:-s3} IS_MULTIWORKSPACE_ENABLED=${IS_MULTIWORKSPACE_ENABLED:-false} IS_WORKSPACE_CREATION_LIMITED_TO_SERVER_ADMINS=${IS_WORKSPACE_CREATION_LIMITED_TO_SERVER_ADMINS:-true} EMAIL_DRIVER=${EMAIL_DRIVER:-logger} EMAIL_FROM_ADDRESS=${EMAIL_FROM_ADDRESS:-noreply@example.com} EMAIL_FROM_NAME=\"${EMAIL_FROM_NAME:-Twenty CRM}\" TELEMETRY_ENABLED=${TELEMETRY_ENABLED:-false} DISABLE_DB_MIGRATIONS=true DISABLE_CRON_JOBS_REGISTRATION=true NODE_OPTIONS=\"${WORKER_NODE_OPTIONS:---max-old-space-size=1024}\"; exec /app/entrypoint.sh yarn worker:prod"`
- **Start command:** `/bin/sh -c "chown -R redis:redis /data 2>/dev/null; exec docker-entrypoint.sh redis-server --requirepass \"$REDIS_PASSWORD\" --appendonly yes --dir /data --maxmemory-policy noeviction"`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/twenty-crm-2)
