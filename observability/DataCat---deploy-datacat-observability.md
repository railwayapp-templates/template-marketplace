# Deploy DataCat on Railway

Self-hosted metrics, logs and traces dashboard

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-datacat-observability)

## About

This template deploys DataCat, an Apache-2.0 self-hosted observability dashboard for metrics, logs, traces, dashboards and monitors, as independent community packaging of replit/datacat at commit f08fb63 (Copyright 2026 The DataCat authors). It is not affiliated with or endorsed by Replit, DataCat, or Datadog. Telemetry is stored in a bundled Postgres service, and OTLP intake is available.

This template runs DataCat, the Apache-2.0 observability dashboard for metrics, logs, traces, dashboards and monitors, as two services: a datacat service built from upstream replit/datacat at commit f08fb63, and a bundled postgres:16-alpine service.

Railway provisions the containers, wires DATABASE_URL to the private Postgres address, generates the session secret and setup token, and handles HTTPS on the public domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:16-alpine` | Database |
| datacat | `ghcr.io/onepush-dev/datacat:f08fb63` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated Postgres superuser password |
| `PUBLIC_URL` | datacat | - | Canonical public HTTPS origin used for invite links and the agent installer; update it if you add a custom domain |
| `DATABASE_URL` | datacat | - | Postgres connection string, built from the bundled postgres service |
| `SESSION_SECRET` | datacat | (secret) | Generated key that signs session cookies |
| `DATACAT_SETUP_TOKEN` | datacat | (secret) | Generated secret the first-run setup page asks for before creating the admin account |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/api/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability

[View on Railway →](https://railway.com/deploy/deploy-datacat-observability)
