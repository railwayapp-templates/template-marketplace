# Deploy railway-litellm-gateway-guide on Railway

Deploy and Host a LiteLLM Gateway with PostgreSQL and Redis on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/railway-litellm-gateway-guide)

## About

Deploy LiteLLM with PostgreSQL and Redis, a pinned container image, a model alias, and a configured model fallback.

Railway runs the gateway and its supporting database and Redis. Supply your own OpenAI API key. The template generates separate gateway master and salt secrets. Inference is billed by OpenAI, and infrastructure is billed by Railway.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:8.2` | Database |
| litellm | [WillRaphaelson/railway-litellm-gateway](https://github.com/WillRaphaelson/railway-litellm-gateway) | Web service |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDISPORT` | redis | 6379 |
| `REDISUSER` | redis | default |
| `REDISPASSWORD` | redis | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `PORT` | litellm | 4000 |
| `OPENAI_API_KEY` | litellm | (secret) |
| `REDIS_PASSWORD` | litellm | (secret) |
| `PRIMARY_API_BASE` | litellm | https://api.openai.com/v1 |
| `STORE_MODEL_IN_DB` | litellm | True |
| `POSTGRES_DB` | postgres | railway |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/health/readiness`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Python, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/railway-litellm-gateway-guide)
