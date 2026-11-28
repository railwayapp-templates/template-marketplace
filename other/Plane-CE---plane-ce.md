# Deploy Plane CE on Railway

Lean Plane CE (Jira/Linear alternative): 1 app + Postgres, Redis, bucket

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/plane-ce)

## About

Plane is an open-source project management tool: issues, cycles (sprints), modules, pages and roadmaps. A self-hosted alternative to Jira and Linear.

This is the leanest Plane Community Edition setup on Railway: the official all-in-one image (v1.5.0, pinned) in **one container**, plus Postgres, Redis and a Railway Storage Bucket. No RabbitMQ and no MinIO (Redis is the job broker, the bucket stores files and gets its CORS rule automatically). Worker processes are capped to keep the bill small, and email works on every Railway plan through a built-in bridge to Resend, Postmark or Brevo.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.6.8@sha256:8b30009c0de4fdb3fb67deb8afab050fe454e9b233c6a2c142ec34fcc51fa7f5` | Database |
| Postgres | `postgres:17.11@sha256:ff87138949ad9a46f32ff23bd6852b52ce024a13dffe9b4087be98292cdd3b4f` | Database |
| Plane | [TalhaRamzan/railway-plane-ce](https://github.com/TalhaRamzan/railway-plane-ce) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | Redis | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `SECRET_KEY` | Plane | (secret) |
| `AWS_SECRET_ACCESS_KEY` | Plane | (secret) |
| `LIVE_SERVER_SECRET_KEY` | Plane | (secret) |

## Configuration

- **Start command:** `/bin/sh -c "chown -R redis:redis /data 2>/dev/null; exec docker-entrypoint.sh redis-server --requirepass \"$REDIS_PASSWORD\" --appendonly yes --dir /data --maxmemory 256mb --maxmemory-policy volatile-lru"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/plane-ce)
