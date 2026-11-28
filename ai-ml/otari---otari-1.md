# Deploy otari on Railway

OpenAI-compatible LLM gateway with Postgres-backed budgets and usage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/otari-1)

## About

Otari is an open-source, OpenAI-compatible LLM gateway for teams that need one secure endpoint across OpenAI, Anthropic, Mistral, Gemini, and other providers. It issues virtual API keys, applies budgets, records usage and cost, and serves a browser dashboard. Railway supplies managed Postgres and durable object storage for a ready-to-use deployment.

This template runs the pinned Otari Docker image with a managed PostgreSQL service and an S3-compatible Railway bucket. The gateway listens on port 8000, runs database migrations on startup, and exposes a public HTTPS domain. Postgres stores keys, users, budgets, and usage; the bucket persists uploaded file bytes across redeploys and replicas.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| otari | `mzdotai/otari:0.27.0` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `PORT` | otari | 8000 |
| `OTARI_SECRET_KEY` | otari | (secret) |
| `OTARI_FILES_BACKEND` | otari | s3 |
| `AWS_SECRET_ACCESS_KEY` | otari | (secret) |
| `OTARI_DEFAULT_PRICING` | otari | true |
| `OTARI_REQUIRE_PRICING` | otari | false |
| `OTARI_FORWARDED_ALLOW_IPS` | otari | * |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v1/health/readiness`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/otari-1)
