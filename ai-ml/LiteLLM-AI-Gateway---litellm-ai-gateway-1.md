# Deploy LiteLLM AI Gateway on Railway

Pinned LiteLLM gateway + Postgres + Redis: 100+ LLMs, keys, budgets

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/litellm-ai-gateway-1)

## About

LiteLLM is an open-source AI gateway: one OpenAI-compatible API in front of 100+ LLM providers (OpenAI, Anthropic, OpenRouter, Gemini, Bedrock, Ollama...), with virtual keys, per-key budgets, rate limits and spend tracking.

This template runs the official LiteLLM proxy image **pinned by digest** (v1.108.13, after the 2026 supply-chain incidents that hit floating tags), with Postgres for keys, models and spend logs and Redis for rate-limit/budget coordination. It deploys with zero inputs: all secrets are generated for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LiteLLM | `ghcr.io/berriai/litellm:v1.108.13@sha256:65a9631f79329779a3371f4bdf185c3a4a93653254743b8722c5cbd9b9dd8a65` | Web service |
| Postgres | `postgres:17.11@sha256:ff87138949ad9a46f32ff23bd6852b52ce024a13dffe9b4087be98292cdd3b4f` | Database |
| Redis | `redis:8.6.8@sha256:8b30009c0de4fdb3fb67deb8afab050fe454e9b233c6a2c142ec34fcc51fa7f5` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `UI_PASSWORD` | LiteLLM | (secret) |
| `REDIS_PASSWORD` | LiteLLM | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |

## Configuration

- **Start command:** `/bin/sh -c "export NUM_WORKERS=${NUM_WORKERS:-1} UI_USERNAME=${UI_USERNAME:-admin} STORE_MODEL_IN_DB=${STORE_MODEL_IN_DB:-True} REDIS_PORT=${REDIS_PORT:-6379} LITELLM_MODE=${LITELLM_MODE:-PRODUCTION} LITELLM_LOG=${LITELLM_LOG:-ERROR} NO_DOCS=${NO_DOCS:-True} ROOT_REDIRECT_URL=${ROOT_REDIRECT_URL:-/ui}; exec /app/docker/prod_entrypoint.sh --port ${PORT:-8080}"`
- **Healthcheck:** `/health/readiness`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass \"$REDIS_PASSWORD\" --save '' --appendonly no --maxmemory 64mb --maxmemory-policy allkeys-lru"`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/litellm-ai-gateway-1)
