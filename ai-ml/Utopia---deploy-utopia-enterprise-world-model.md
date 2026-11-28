# Deploy Utopia on Railway

Open-source enterprise world model: dated facts, review queue, MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-utopia-enterprise-world-model)

## About

Utopia is an open-source knowledge base that records when facts were true and when the system learned them, so "who held this role last March" gets a dated, sourced answer.

This template runs the open-source Utopia server from the deeplethe/utopia project, released under Apache-2.0, as one app service beside a pgvector Postgres 16 database.

Railway handles provisioning, volumes, a public domain with TLS, restarts and the Postgres connection wiring.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Utopia | `ghcr.io/onepush-dev/utopia:0.1.0-rc9` | Web service |
| Postgres | `pgvector/pgvector:0.8.7-pg16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `UTOPIA_DATABASE_URL` | Utopia | - | Postgres (pgvector) connection string, referenced from the Postgres service |
| `DATABASE_URL` | Postgres | - | Private connection string other services use to reach Postgres |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated password for the postgres superuser |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-utopia-enterprise-world-model)
