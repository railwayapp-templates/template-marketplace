# Deploy ElizaOS Agent Server + pgvector on Railway

ElizaOS v2 agent server with token auth and pgvector memory

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/elizaos-agent-server-pgvector)

## About

ElizaOS is an open source TypeScript framework for autonomous AI agents with characters, memory, plugins and connectors for Discord, Telegram and X. This template runs the official ElizaOS v2 agent server as a headless API, backed by Postgres with pgvector for agent memory.

The template deploys the official `ghcr.io/elizaos/eliza` image (pinned build `sha-a13a21d`, the boot verified build of the v2.0.5 line) and a `pgvector/pgvector:0.8.2-pg17` database on Railway's private network. The agent API listens on port 2138 behind your Railway domain and is protected from the first deploy by a generated owner token: every `/api` route returns 401 without it. The server boots with no LLM key at all, so you can deploy first and add a provider key afterwards. State (config, encrypted vault, workspace) lives on a volume at `/data`.

This image ships no web dashboard. You use the agent through its REST and WebSocket API, or connect the ElizaOS desktop or mobile app to it as a remote agent with a pairing code.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:0.8.2-pg17` | Database |
| ElizaOS | `ghcr.io/elizaos/eliza:sha-a13a21d` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | eliza | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (includes port). Referenced by ElizaOS as POSTGRES_URL. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser (ElizaOS runs CREATE EXTENSION vector, fuzzystrmatch, pgcrypto and pg_trgm on boot, which needs it). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `PORT` | ElizaOS | 2138 | Agent API listen port. The image entrypoint copies PORT into ELIZA_PORT and ELIZA_API_PORT, and Railway's healthcheck probes $PORT, so keep it equal to the domain target port. |
| `POSTGRES_URL` | ElizaOS | - | Postgres with pgvector over the private network. Remove it to fall back to embedded PGlite under /data. |
| `ELIZA_API_BIND` | ElizaOS | :: | Listen address. The image default is 127.0.0.1 (unreachable from Railway); :: is a dual stack Node listener for the IPv4 healthcheck and the IPv6 private network. |
| `OPENAI_API_KEY` | ElizaOS | (secret) | Optional. Add an LLM provider key after deploy to let the agent reply (OpenAI, or set ANTHROPIC_API_KEY instead). The server boots without one. |
| `ELIZA_API_TOKEN` | ElizaOS | (secret) | Owner API token. Every /api route except /api/health and the pairing handshake needs Authorization: Bearer <token>. Also used to fetch a pairing code for the ElizaOS app. |
| `ELIZA_STATE_DIR` | ElizaOS | /data | State root on the volume: eliza.json config, vault, credentials and the agent workspace. |
| `ANTHROPIC_API_KEY` | ElizaOS | (secret) | Optional. Anthropic (Claude) key as an alternative to OPENAI_API_KEY. |
| `ELIZA_ALLOWED_ORIGINS` | ElizaOS | - | Optional comma separated browser origins allowed to call the API with CORS (for a web client on another domain). |
| `ELIZA_VAULT_PASSPHRASE` | ElizaOS | - | Master passphrase for the encrypted secrets vault (a headless Linux host has no OS keychain). Set once and never rotate, or stored provider credentials become unreadable. |
| `ELIZA_AGENT_CHARACTER_JSON` | ElizaOS | {"name":"Eliza","bio":["A helpful ElizaOS agent running on Railway."],"system":"You are Eliza, a helpful assistant."} | Optional character override (JSON with name, bio, system). Delete it to manage the character from the API or the ElizaOS app instead. |
| `ELIZA_DISABLE_LOCAL_EMBEDDINGS` | ElizaOS | 1 | Skips downloading and running a local embedding model (several hundred MB of RAM and disk). Embeddings come from your LLM provider once a key is set. |

## Configuration

- **Start command:** `docker-entrypoint.sh postgres -c "listen_addresses=*"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/elizaos-agent-server-pgvector)
