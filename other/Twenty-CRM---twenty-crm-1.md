# Deploy Twenty CRM on Railway

One-click Twenty CRM: app, worker, Postgres, Redis and file storage

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/twenty-crm-1)

## About

Twenty is the open-source CRM: a modern, fast alternative to Salesforce and HubSpot for managing companies, people, opportunities and workflows. This template is a real one-click setup. One click gives the full Twenty stack, wired together and ready to sign in.

Twenty runs as two processes from the same image: the web app, which also runs database setup and migrations on boot, and a background worker for email and calendar sync, workflows and imports. Both need Postgres, Redis and shared file storage. This template deploys all of it: the official Twenty image as app and worker, Postgres and Redis on persistent volumes and Railway's private network, and a Railway Storage Bucket for uploads, since the two processes can't share a disk. Passwords and the encryption key are generated per deploy, so there's nothing to fill in. The first boot takes about 5 minutes. Sign up as soon as it's live: the first account becomes the admin.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| twenty-worker | `twentycrm/twenty:v2.49.0` | Worker |
| Redis | `redis:8.2` | Database |
| twenty | `twentycrm/twenty:v2.49.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `STORAGE_TYPE` | twenty-worker | s3 |
| `STORAGE_S3_REGION` | twenty-worker | auto |
| `DISABLE_DB_MIGRATIONS` | twenty-worker | true |
| `STORAGE_S3_SECRET_ACCESS_KEY` | twenty-worker | (secret) |
| `DISABLE_CRON_JOBS_REGISTRATION` | twenty-worker | true |
| `REDISPORT` | Redis | 6379 |
| `REDISUSER` | Redis | default |
| `REDISPASSWORD` | Redis | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |
| `PORT` | twenty | 3000 |
| `NODE_PORT` | twenty | 3000 |
| `STORAGE_TYPE` | twenty | s3 |
| `STORAGE_S3_REGION` | twenty | auto |
| `STORAGE_S3_SECRET_ACCESS_KEY` | twenty | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `yarn worker:prod`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH --maxmemory-policy noeviction"`
- **Volume:** `/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/twenty-crm-1)
