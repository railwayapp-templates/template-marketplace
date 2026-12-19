# Deploy Honcho on Railway

Deploy and Host Honcho agent memory (API, worker, pgvector) with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/honcho-1)

## About

Honcho is an open-source memory layer for AI agents. It stores conversations, works out in the background what it has learned about each user or agent, and answers questions about them through an API. This is an unofficial template that deploys the official `plastic-labs/honcho` image (v3.8.0); it is not affiliated with Plastic Labs.

This template runs three services:

- **honcho-api**: the HTTP API on port 8000, public, with authentication switched ON. Every request needs a bearer token, and you create the admin token yourself (see Implementation Details).
- **honcho-deriver**: the background worker that turns stored messages into memory. It runs all the time and calls your LLM provider as messages arrive. Without it, messages are stored but nothing is learned from them.
- **honcho-db**: Postgres 15 with pgvector on a persistent volume. Embeddings are stored here too.

The only value you must supply is `LLM_OPENAI_API_KEY`. No key is included, and you pay your provider directly for memory extraction. The token-signing secret `AUTH_JWT_SECRET` is generated for you at deploy time. Redis is left out and caching falls back to memory, which is fine for light use.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| honcho-api | `ghcr.io/plastic-labs/honcho:v3.8.0` | Web service |
| honcho-db | `pgvector/pgvector:0.8.6-pg15` | Database |
| honcho-deriver | `ghcr.io/plastic-labs/honcho:v3.8.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | honcho-api | 8000 | Port the API listens on (8000). |
| `LOG_LEVEL` | honcho-api | INFO | Log verbosity: DEBUG, INFO, WARNING, ERROR. |
| `API_WORKERS` | honcho-api | 1 | Number of API worker processes (default 1). |
| `AUTH_USE_AUTH` | honcho-api | true | Require a JWT bearer token on every API call. Leave true on a public URL. |
| `CACHE_ENABLED` | honcho-api | false | Redis caching. false = in-memory fallback, no Redis service needed. |
| `AUTH_JWT_SECRET` | honcho-api | (secret) | Auto-generated signing secret for Honcho's API tokens. Keep it private; you mint tokens from it. |
| `DB_CONNECTION_URI` | honcho-api | - | Postgres connection string built from the honcho-db service (private network). |
| `HONCHO_PUBLIC_URL` | honcho-api | - | Public https URL of this API, for your agents and SDK base_url. |
| `VECTOR_STORE_TYPE` | honcho-api | pgvector | Where embeddings are stored. pgvector uses the same Postgres. |
| `LLM_OPENAI_API_KEY` | honcho-api | (secret) | Your OpenAI API key (or key for an OpenAI-compatible proxy). Honcho will not start without an LLM provider. Not included in the template. |
| `POSTGRES_DB` | honcho-db | postgres | Name of the Postgres database Honcho uses. |
| `POSTGRES_USER` | honcho-db | (secret) | Postgres superuser name used by Honcho. |
| `POSTGRES_PASSWORD` | honcho-db | (secret) | Auto-generated password for the honcho-db Postgres service. |
| `LOG_LEVEL` | honcho-deriver | INFO | Log verbosity: DEBUG, INFO, WARNING, ERROR. |
| `AUTH_USE_AUTH` | honcho-deriver | true | Require a JWT bearer token on every API call. Leave true on a public URL. |
| `CACHE_ENABLED` | honcho-deriver | false | Redis caching. false = in-memory fallback, no Redis service needed. |
| `AUTH_JWT_SECRET` | honcho-deriver | (secret) | Signing secret shared with honcho-api (referenced, not regenerated). Keep it private. |
| `DB_CONNECTION_URI` | honcho-deriver | - | Postgres connection string built from the honcho-db service (private network). |
| `VECTOR_STORE_TYPE` | honcho-deriver | pgvector | Where embeddings are stored. pgvector uses the same Postgres. |
| `LLM_OPENAI_API_KEY` | honcho-deriver | (secret) | LLM key shared with honcho-api (set it once on honcho-api). Memory extraction needs it. |

## Configuration

- **Start command:** `sh docker/entrypoint.sh`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "/app/.venv/bin/python scripts/provision_db.py && exec /app/.venv/bin/python -m src.deriver"`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/honcho-1)
