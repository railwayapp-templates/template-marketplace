# Deploy Hindsight on Railway

Deploy and Host Hindsight agent memory (API, web UI, pgvector) with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hindsight-2)

## About

Hindsight is an open-source memory system for AI agents. It retains conversations and documents, builds structured memory (facts, entities, observations) and answers recall and reflect queries over it, through a REST API, an MCP endpoint and a web UI. This is an unofficial template that deploys the official Hindsight images (v1.3.2); it is not affiliated with Vectorize.

This template runs Hindsight as three services:

- **hindsight-api**: REST API and MCP endpoint on port 8888, public, with API-key auth switched ON. Every request needs `Authorization: Bearer `; the key is generated for you at deploy time (find it in the hindsight-api variables). `/health`, `/docs` and `/metrics` stay open.
- **hindsight-ui**: the Control Plane web UI on port 9999, public, protected by a generated access key (`HINDSIGHT_CP_ACCESS_KEY`). It talks to the API over Railway's private network and forwards the API key itself.
- **hindsight-db**: Postgres 17 with pgvector on a persistent volume.

Embeddings run locally inside the API container (BAAI/bge-small-en-v1.5). The neural reranker is off by default (RRF fusion) to keep RAM near 1.5 GB.

The only value you must supply is `HINDSIGHT_API_LLM_API_KEY`, the key for your LLM provider (OpenAI by default). Memory extraction calls that provider, and you pay it directly.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hindsight-db | `pgvector/pgvector:0.8.6-pg17` | Database |
| hindsight-ui | `ghcr.io/vectorize-io/hindsight-control-plane:1.3.2` | Web service |
| hindsight-api | `ghcr.io/vectorize-io/hindsight-api:1.3.2` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | hindsight-db | postgres | - |
| `POSTGRES_USER` | hindsight-db | (secret) | - |
| `POSTGRES_PASSWORD` | hindsight-db | (secret) | - |
| `PORT` | hindsight-ui | 9999 | - |
| `HINDSIGHT_CP_DATAPLANE_API_KEY` | hindsight-ui | (secret) | - |
| `PORT` | hindsight-api | 8888 | - |
| `HINDSIGHT_API_HOST` | hindsight-api | 0.0.0.0 | - |
| `HINDSIGHT_API_PORT` | hindsight-api | 8888 | - |
| `HINDSIGHT_API_LLM_API_KEY` | hindsight-api | (secret) | Your OpenAI-compatible API key (required for memory extraction) |
| `HINDSIGHT_API_LLM_PROVIDER` | hindsight-api | openai | - |
| `HINDSIGHT_API_TENANT_API_KEY` | hindsight-api | (secret) | - |
| `HINDSIGHT_API_TENANT_EXTENSION` | hindsight-api | hindsight_api.extensions.builtin.tenant:ApiKeyTenantExtension | - |
| `HINDSIGHT_API_RERANKER_PROVIDER` | hindsight-api | rrf | - |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hindsight-2)
