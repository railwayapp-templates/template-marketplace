# Deploy Plane | (Just Updated) Jira & Linear Alternative Whose Admin Isn't Claimable By Strangers on Railway

Self-hosted Jira & Linear alternative; admin not claimable by strangers

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/plane-or-just-updated-jira-and-linear-al)

## About

Plane is an open-source project and product management tool — a self-hosted alternative to Jira and Linear covering issues, cycles, modules, and roadmaps. This template deploys the community all-in-one image, pinned by digest to v1.4.1, as five preconfigured services with your admin account seeded on first boot.

This template runs Plane's all-in-one community image (web, API, background workers, and realtime server under one process) alongside Postgres, Redis, RabbitMQ, and MinIO for object storage. Every stateful service carries its own volume, so your issues, uploads, and job queue survive redeploys. The wrapper seeds an instance admin from `ADMIN_EMAIL` / `ADMIN_PASSWORD` before the public port opens and re-applies the password on every boot — so a redeploy is a working password reset. Public signup is disabled and telemetry is off by default. The admin console lives at `/god-mode`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:8.2.1-alpine` | Database |
| postgres | `postgres:16.4-alpine` | Database |
| plane | `ghcr.io/bon5co/plane-railway:1.5.0` | Web service |
| minio | `pgsty/silo:RELEASE.2026-11-12T00-00-00Z` | Web service |
| rabbitmq | `rabbitmq:4.1-alpine` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | redis | (secret) |
| `POSTGRES_DB` | postgres | plane |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `AWS_REGION` | plane | us-east-1 |
| `SECRET_KEY` | plane | (secret) |
| `ADMIN_PASSWORD` | plane | (secret) |
| `AWS_S3_BUCKET_NAME` | plane | uploads |
| `AWS_SECRET_ACCESS_KEY` | plane | (secret) |
| `LIVE_SERVER_SECRET_KEY` | plane | (secret) |
| `MINIO_ROOT_USER` | minio | (secret) |
| `MINIO_ROOT_PASSWORD` | minio | (secret) |
| `RABBITMQ_DEFAULT_USER` | rabbitmq | (secret) |
| `RABBITMQ_DEFAULT_VHOST` | rabbitmq | plane |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'export APP_PROTOCOL=https BUCKET_NAME=uploads FILE_SIZE_LIMIT=5242880 GUNICORN_WORKERS=1 NODE_OPTIONS=--max-old-space-size=512; exec /railway-entrypoint.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found; exec silo server --address "[::]:$PORT" --console-address 127.0.0.1:9001 /data'`
- **Volume:** `/var/lib/rabbitmq`

**Category:** Other

[View on Railway →](https://railway.com/deploy/plane-or-just-updated-jira-and-linear-al)
