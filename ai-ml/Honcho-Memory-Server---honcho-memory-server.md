# Deploy Honcho Memory Server on Railway

Agent memory API with deriver worker and pgvector, JWT auth on by default

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/honcho-memory-server)

## About

Honcho is an open source memory layer for AI agents by Plastic Labs. Your app stores workspaces, peers, sessions and messages through a REST API, and a background worker reasons over them to build long term memories, peer cards and summaries that agents can query in natural language.

Honcho runs as an API server and a background worker (the deriver) that share one Postgres database with pgvector. This template uses the official `ghcr.io/plastic-labs/honcho:v3.6.1` image for both, runs database migrations on boot, and keeps Postgres on Railway's private network. JWT auth is on from the first deploy with a generated signing secret, so the public API never accepts anonymous writes. Redis is optional upstream (cache only) and is left out.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:pg17` | Database |
| Honcho Deriver | `ghcr.io/plastic-labs/honcho:v3.6.1` | Worker |
| Honcho | `ghcr.io/plastic-labs/honcho:v3.6.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | honcho | Database name. |
| `DATABASE_URL` | Postgres | - | Private network connection string (includes the port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser (Honcho runs CREATE EXTENSION vector, pg_trgm and btree_gin on boot). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql, GUI clients and backups). |
| `DATABASE_PRIVATE_URL` | Postgres | - | Private network connection string (same as DATABASE_URL). |
| `LOG_LEVEL` | Honcho Deriver | INFO | Log level: DEBUG, INFO, WARNING or ERROR. |
| `AUTH_USE_AUTH` | Honcho Deriver | - | Mirrors the API setting. |
| `CACHE_ENABLED` | Honcho Deriver | - | Mirrors the API setting. |
| `AUTH_JWT_SECRET` | Honcho Deriver | (secret) | Mirrors the API secret. |
| `DB_CONNECTION_URI` | Honcho Deriver | - | Same database as the API. The deriver polls a queue table in Postgres. |
| `LLM_OPENAI_API_KEY` | Honcho Deriver | (secret) | Follows the key set on the Honcho service. Without a key the deriver runs but cannot derive memories. |
| `PORT` | Honcho | 8000 | API listen port. The image entrypoint runs fastapi on 8000 and Railway's healthcheck probes $PORT, so keep this at 8000. |
| `LOG_LEVEL` | Honcho | INFO | Log level: DEBUG, INFO, WARNING or ERROR. |
| `AUTH_USE_AUTH` | Honcho | true | JWT auth on every /v3 route. Leave true for any instance with a public domain. |
| `CACHE_ENABLED` | Honcho | false | Redis cache is optional upstream and not included in this template. Set CACHE_URL and true if you add Redis. |
| `AUTH_JWT_SECRET` | Honcho | (secret) | HS256 signing secret for API keys. Mint an admin key with scripts/generate_jwt.py --admin inside the Honcho service (see the template README). Rotating it invalidates every key. |
| `DB_CONNECTION_URI` | Honcho | - | Postgres connection string. Honcho needs the postgresql+psycopg:// scheme (a plain postgresql:// URL makes SQLAlchemy look for psycopg2, which is not installed). |
| `LLM_OPENAI_API_KEY` | Honcho | (secret) | Optional at boot. Powers memory reasoning (deriver), summaries, dreams, the dialectic chat endpoint and message embeddings. Without it Honcho still stores workspaces, peers, sessions and messages. |

## Configuration

- **Start command:** `docker-entrypoint.sh postgres -c "listen_addresses=*" -c "max_connections=200"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'cd /app; if [ -z "$EMBED_MESSAGES" ]; then if [ -n "$LLM_OPENAI_API_KEY$LLM_GEMINI_API_KEY" ]; then EMBED_MESSAGES=true; else EMBED_MESSAGES=false; fi; export EMBED_MESSAGES; fi; /app/.venv/bin/python scripts/provision_db.py && exec /app/.venv/bin/python -m src.deriver'`
- **Start command:** `sh -c 'cd /app; if [ -z "$EMBED_MESSAGES" ]; then if [ -n "$LLM_OPENAI_API_KEY$LLM_GEMINI_API_KEY" ]; then EMBED_MESSAGES=true; else EMBED_MESSAGES=false; fi; export EMBED_MESSAGES; fi; exec sh docker/entrypoint.sh'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/honcho-memory-server)
