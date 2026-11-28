# Deploy LiteLLM 1.110 (Postgres + Redis) on Railway

LLM gateway for 100+ models: virtual keys, spend, Redis cache, UI login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/litellm-1110-postgres-redis)

## About

LiteLLM is an open-source AI gateway: one OpenAI-compatible API in front of 100+ model providers (OpenAI, Anthropic, Gemini, OpenRouter, Bedrock, Azure, Ollama and more). Give every app or teammate its own virtual key with budgets and rate limits, track spend per key, cache responses and switch providers without changing your code.

The LiteLLM proxy is a Python server with an admin UI. It keeps virtual keys, teams, models added in the UI and spend logs in PostgreSQL, and uses Redis for response caching and for rate limits and usage shared between replicas. In production it needs a master key, a salt key that encrypts stored provider keys, an admin UI password and a pinned version, because it migrates its database on start.

This template runs LiteLLM with PostgreSQL 18 and Redis on Railway's private network, generates every key and the admin password for you, and wires Redis into the proxy config.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.12` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| LiteLLM | `litellm/litellm-database:v1.110.3` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `PORT` | LiteLLM | 4000 | Port the proxy listens on |
| `REDIS_HOST` | LiteLLM | - | Redis host (auto-configured) |
| `REDIS_PORT` | LiteLLM | - | Redis port (auto-configured) |
| `UI_PASSWORD` | LiteLLM | (secret) | Admin UI password (generated). Read it here after deploy |
| `UI_USERNAME` | LiteLLM | (secret) | Admin UI user (open /ui) |
| `DATABASE_URL` | LiteLLM | - | Postgres: virtual keys, teams, models, spend logs (auto-configured) |
| `GEMINI_API_KEY` | LiteLLM | (secret) | Google AI Studio key, for models like gemini/gemini-2.5-flash. Optional: set the providers you use |
| `LITELLM_CONFIG` | LiteLLM | # Any model name is passed through to its provider: gpt-4o-mini, anthropic/claude-haiku-4-5,
# gemini/gemini-2.5-flash, openrouter/vendor/model, ... The provider key comes from the matching
# *_API_KEY variable. Models added in the admin UI (stored in Postgres) work too.
model_list:
  - model_name: "*"
    litellm_params:
      model: "*"
litellm_settings:
  drop_params: true
  # Redis response cache. default_off: a request is cached only when it asks for it,
  # e.g. extra_body {"cache": {"use-cache": true}}. Change mode to default_on to cache everything.
  cache: true
  cache_params:
    type: redis
    host: os.environ/REDIS_HOST
    port: os.environ/REDIS_PORT
    password: os.environ/REDIS_PASSWORD
    mode: default_off
    ttl: 600
router_settings:
  # rpm/tpm limits and usage shared through Redis (needed when you run several replicas)
  redis_host: os.environ/REDIS_HOST
  redis_port: os.environ/REDIS_PORT
  redis_password: os.environ/REDIS_PASSWORD
 | LiteLLM proxy config, written to /tmp/litellm.yaml on start (wildcard models, Redis cache) |
| `OPENAI_API_KEY` | LiteLLM | (secret) | OpenAI key, for models like gpt-4o-mini. Optional: set the providers you use |
| `REDIS_PASSWORD` | LiteLLM | (secret) | Redis password (auto-configured) |
| `LITELLM_SALT_KEY` | LiteLLM | - | Encrypts provider keys stored in the database (generated). Never change it after the first deploy |
| `ANTHROPIC_API_KEY` | LiteLLM | (secret) | Anthropic key, for models like anthropic/claude-haiku-4-5. Optional: set the providers you use |
| `LITELLM_TELEMETRY` | LiteLLM | False | Anonymous usage telemetry to the LiteLLM team (False = off) |
| `STORE_MODEL_IN_DB` | LiteLLM | True | Keep models and virtual keys added in the UI or API in LiteLLM Postgres |
| `LITELLM_MASTER_KEY` | LiteLLM | - | Admin key for the API (generated). Use it to create virtual keys for apps and users; don't hand it out |
| `OPENROUTER_API_KEY` | LiteLLM | (secret) | OpenRouter key, for models like openrouter/meta-llama/llama-3.3-70b-instruct. Optional: set the providers you use |
| `LITELLM_LOCAL_MODEL_COST_MAP` | LiteLLM | True | Use the model price list bundled in the image instead of downloading it at start |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory 256mb --maxmemory-policy volatile-lru --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "printenv LITELLM_CONFIG > /tmp/litellm.yaml && exec docker/prod_entrypoint.sh --config /tmp/litellm.yaml --port $PORT"`
- **Healthcheck:** `/health/liveliness`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/litellm-1110-postgres-redis)
