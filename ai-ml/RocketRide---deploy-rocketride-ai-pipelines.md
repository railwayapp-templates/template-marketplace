# Deploy RocketRide on Railway

AI pipeline engine with visual builder, SDKs, MCP and pgvector

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-rocketride-ai-pipelines)

## About

This template deploys the RocketRide engine, an open-source AI pipeline engine, together with a bundled pgvector database.

This template runs the RocketRide engine on Railway so the pipelines, uploaded files and vector data stay in services you control.

This is independent community packaging of rocketride-org/rocketride-server 3.6.0. It is not affiliated with or endorsed by RocketRide or Aparavi Software AG.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgvector | `pgvector/pgvector:0.8.0-pg16` | Database |
| rocketride | `ghcr.io/onepush-dev/rocketride-engine:3.6.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | pgvector | - | Private connection string for the pgvector database |
| `POSTGRES_PASSWORD` | pgvector | (secret) | Generated superuser password for the pgvector database |
| `POSTGRES_URL` | rocketride | - | Connection string for the bundled pgvector store |
| `ROCKETRIDE_APIKEY` | rocketride | - | API key the UI, SDKs, VS Code and MCP clients must present |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/version`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-rocketride-ai-pipelines)
