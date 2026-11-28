# Deploy fulfilling-light on Railway

Deploy OpenClaw Mission Control on Railway for AI agent orchestration.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fulfilling-light)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/aNqKt2?utm_medium=integration&utm_source=template&utm_campaign=generic)

OpenClaw Mission Control is a centralized operations and governance dashboard for
running OpenClaw across teams. It brings agent management, task orchestration,
approval controls, gateway operations, and activity history into one interface.

This template deploys the Railway-adapted Chinese fork maintained at
[`wsbjj/openclaw-mission-control`](https://github.com/wsbjj/openclaw-mission-control).

The template provisions the frontend, backend API, PostgreSQL, and Redis services
needed by Mission Control. Railway supplies the public domain, TLS, environment
variables, logs, and managed persistent storage for the databases.

The backend exposes its health endpoint at `/healthz`. The frontend is the main
operator interface and connects to the backend through Railway's private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| renewed-upliftment | [wsbjj/openclaw-mission-control](https://github.com/wsbjj/openclaw-mission-control) (root: /backend) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| efficient-commitment | [wsbjj/openclaw-mission-control](https://github.com/wsbjj/openclaw-mission-control) (root: /frontend) | Web service |
| Redis | `redis:8.2.1` | Database |
| openclaw-mission-control | [wsbjj/openclaw-mission-control](https://github.com/wsbjj/openclaw-mission-control) (root: /backend) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `LOCAL_AUTH_TOKEN` | renewed-upliftment | (secret) |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `REDISPASSWORD` | Redis | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |
| `LOCAL_AUTH_TOKEN` | openclaw-mission-control | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** TypeScript, Python, Jinja, Shell, CSS, Makefile, Dockerfile, JavaScript, Mako

[View on Railway →](https://railway.com/deploy/fulfilling-light)
