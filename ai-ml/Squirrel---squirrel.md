# Deploy Squirrel on Railway

Unified LLM API gateway with smart routing and failover.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/squirrel)

## About

Squirrel LLM Gateway is an open-source, self-hosted AI API gateway that unifies access to multiple Large Language Model (LLM) providers. It offers intelligent model routing, automatic failover, load balancing, API key management, request logging, and cost analytics. Squirrel supports OpenAI-compatible and Anthropic-compatible APIs through a centralized management dashboard.

Hosting Squirrel LLM Gateway on Railway provides a centralized API endpoint for connecting applications to multiple AI providers without managing complex infrastructure.

This template uses the official Docker image with a lightweight, single-service architecture powered by SQLite. Railway handles container deployment, HTTPS networking, and persistent storage through an attached volume.

The gateway runs on port `8000` and includes a web-based administration dashboard for managing providers, model mappings, API keys, routing policies, and usage analytics.

Once deployed, applications can connect to Squirrel using OpenAI-compatible SDKs and API endpoints, while the gateway handles upstream provider communication, retries, and request routing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Squirrel | `ghcr.io/mylxsw/llm-gateway:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `DEBUG` | false | Disable debug mode |
| `DATABASE_URL` | sqlite+aiosqlite:////data/llm_gateway.db | Persistent database path |
| `DATABASE_TYPE` | sqlite | SQLite database |
| `KV_STORE_TYPE` | database | Database-backed key-value store |
| `ADMIN_PASSWORD` | (secret) | Auto-generated admin password |
| `ADMIN_USERNAME` | (secret) | Administrator username |
| `ENCRYPTION_KEY` | - | Base64-encoded 32-byte encryption key |
| `LOG_RETENTION_DAYS` | 7 | Log retention period |
| `RATE_LIMIT_ENABLED` | false | Optional rate limiting |
| `ENABLE_VIEW_API_KEYS` | (secret) | Hide stored API keys |
| `LOG_DETAIL_RETENTION_DAYS` | 7 | Detailed log retention period |
| `ALLOW_UNAUTHENTICATED_ADMIN` | false | Require administrator authentication |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/squirrel)
