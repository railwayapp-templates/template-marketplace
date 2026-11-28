# Deploy Dify on Railway

Dify | Production Self-Hosted Stack deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dify)

## About

Dify is the leading open-source LLM application development platform (65,000+ ★), combining AI workflow orchestration, RAG pipelines, agent capabilities, model management, and visual app building.

This production-ready template deploys the full-featured, multi-tier Dify architecture on Railway with zero manual configuration: PostgreSQL with native `pgvector` extension, Redis for asynchronous task queues, dedicated Celery background workers, Next.js frontend, and an integrated edge routing gateway.

This template provisions an enterprise-grade 6-service production stack:

- **Edge Gateway (Nginx):** Unified entrypoint handling HTTPS termination, dynamic DNS resolution over private WireGuard networking, and unified routing. Eliminates cross-origin CORS preflights and cookie-dropping issues on modern browsers.
- **Web Frontend (`dify-web`):** Next.js application powering the Dify Studio, visual workflow canvas, prompt engineering workspace, and published web apps.
- **API Backend (`dify-api`):** Python/Flask core managing workspace permissions, REST APIs, model provider integrations, and running automated schema migrations on startup.
- **Dedicated Celery Worker (`dify-worker`):** Asynchronous background queue processing document parsing, chunking, embedding generation, RAG indexing, and long-running agent workflows. Capped concurrency ensures predictable memory usage and prevents OOM errors.
- **Managed PostgreSQL (`pgvector`):** High-performance relational database with built-in vector similarity search (`pgvector`), completely eliminating the overhead of external vector database clusters.
- **Managed Redis:** In-memory cache and Celery message broker powering real-time workflow coordination and session persistence.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| web | `langgenius/dify-web:1.19.0` | Worker |
| api | `langgenius/dify-api:1.19.0` | Worker |
| worker | `langgenius/dify-api:1.19.0` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| gateway | `nginx:alpine` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDISPASSWORD` | Redis | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |
| `SECRET_KEY` | api | (secret) |
| `DB_PASSWORD` | api | (secret) |
| `DB_USERNAME` | api | (secret) |
| `PGVECTOR_USER` | api | (secret) |
| `REDIS_PASSWORD` | api | (secret) |
| `PGVECTOR_PASSWORD` | api | (secret) |
| `SECRET_KEY` | worker | (secret) |
| `DB_PASSWORD` | worker | (secret) |
| `DB_USERNAME` | worker | (secret) |
| `PGVECTOR_USER` | worker | (secret) |
| `REDIS_PASSWORD` | worker | (secret) |
| `PGVECTOR_PASSWORD` | worker | (secret) |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/dify)
