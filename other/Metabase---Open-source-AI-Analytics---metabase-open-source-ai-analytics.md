# Deploy Metabase - Open source AI Analytics on Railway

Deploy and Host Metabase - Open source AI Analytics with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/metabase-open-source-ai-analytics)

## About

Self-host Metabase Open Source for SQL questions, charts and dashboards, with a PostgreSQL application database included.

The template contains `Metabase` using `metabase/metabase:v0.65.8.2` and `Postgres` using the PostgreSQL `17` image channel. Metabase’s `MB_DB_*` variables already reference the included Postgres database. This database stores Metabase accounts, questions and dashboard settings; it does not automatically contain your business data.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Metabase | `metabase/metabase:v0.65.8.2@sha256:2f8681f7bcb9e754a7f81d2c47c23ccfc31fb96dec1f3b31f733f99cfd112874` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17@sha256:87d495b1700883f005d0c79fcc6114a911e6b083471a2083fa61a776278cbc9d` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Metabase | 3000 | - |
| `MB_DB_TYPE` | Metabase | postgres | - |
| `MB_DB_USER` | Metabase | (secret) | - |
| `MB_PASSWORD_COMPLEXITY` | Metabase | (secret) | - |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Metabase | true | - |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/metabase-open-source-ai-analytics)
