# Deploy cvengine on Railway

AI-first external attack surface assessment with continuous discovery

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cvengine)

## About

CVEngine is a self-hosted attack-surface management platform that continuously discovers internet-facing assets, inventories services, correlates current CVEs with observed products and versions, and validates findings with read-only checks. Its Django dashboard, REST API, MCP integration, Celery workers, scanners, PostgreSQL database, and Redis broker provide one operational security workspace.

Railway runs CVEngine as a Docker-only deployment with a bundled web and worker service, plus dedicated PostgreSQL and Redis services. Railway provides managed networking, persistent volumes, public HTTPS routing, deployment logs, and service health status.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:8.8.4` | Database |
| cvengine | `xiaosong233/cvengine-railway:latest` | Web service |
| postgres | `postgres:18.6` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | redis | (secret) |
| `PORT` | cvengine | 8080 |
| `DEBUG` | cvengine | 0 |
| `POSTGRES_DB` | cvengine | cvengine |
| `RENGINE_HOME` | cvengine | /usr/src/app |
| `POSTGRES_PORT` | cvengine | 5432 |
| `POSTGRES_USER` | cvengine | (secret) |
| `CVENGINE_NAABU` | cvengine | 0 |
| `REDIS_PASSWORD` | cvengine | (secret) |
| `RENGINE_RESULTS` | cvengine | /usr/src/scan_results |
| `GUNICORN_WORKERS` | cvengine | 2 |
| `CELERY_AUTORELOAD` | cvengine | 0 |
| `CVENGINE_CVE_SEED` | cvengine | 0 |
| `POSTGRES_PASSWORD` | cvengine | (secret) |
| `RENGINE_SECRET_KEY` | cvengine | (secret) |
| `CLASSIC_CONCURRENCY` | cvengine | 2 |
| `DISCOVERY_CONCURRENCY` | cvengine | 1 |
| `DJANGO_SUPERUSER_EMAIL` | cvengine | admin@cvengine.local |
| `DJANGO_SUPERUSER_PASSWORD` | cvengine | (secret) |
| `DJANGO_SUPERUSER_USERNAME` | cvengine | (secret) |
| `POSTGRES_DB` | postgres | cvengine |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Start command:** `sh -c 'exec redis-server --appendonly yes --requirepass "$REDIS_PASSWORD"'`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/usr/src/scan_results`
- **Volume:** `/var/lib/postgresql`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/cvengine)
