# Deploy AI-Routing-server on Railway

Multi-provider AI API gateway with metering, billing, and admin console.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-routing-server)

## About

AI-Routing-server is a self-hosted AI API gateway that exposes an OpenAI-compatible API and routes requests across multiple upstream AI providers. It includes an administrator console, API key management, usage metering, billing controls, and operational settings in a single Go binary with a bundled web UI.

This template creates a Railway project with two services:

- **ai-routing-server** — built from the repository's root `Dockerfile` and connected to the bundled PostgreSQL service through `DATABASE_URL`.
- **Postgres** — a persistent PostgreSQL database with a volume for application data.

`MASTER_KEY` is generated automatically during deployment using a Railway template secret function, so no manual key generation is required. `SECURE_COOKIES` is enabled by default and the healthcheck path is set to `/readyz`, which verifies the database connection and schema migrations before a deployment is considered ready.

After the first deployment finishes, generate a public domain in **Settings → Networking** if Railway did not create one automatically. Open the public URL and register the first account; that account becomes the initial administrator. Provider credentials, API keys, SMTP settings, policies, and other application options are managed in the web console after deployment.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| ai-routing-server | [Hemmin-AI/AI-Routing-server](https://github.com/Hemmin-AI/AI-Routing-server) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Name of the database created on first startup. |
| `DATABASE_URL` | Postgres | - | Internal PostgreSQL connection string for the Postgres service. |
| `POSTGRES_USER` | Postgres | (secret) | PostgreSQL superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated password for the PostgreSQL superuser. |
| `MASTER_KEY` | ai-routing-server | - | 64-character hex key used to encrypt stored secrets. Auto-generated on deploy; do not change it later. |
| `DATABASE_URL` | ai-routing-server | - | PostgreSQL connection string linked to the Postgres service. |
| `SECURE_COOKIES` | ai-routing-server | true | Require HTTPS for session cookies. Keep this enabled on Railway public domains. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Go, TypeScript, Shell, PLpgSQL, CSS, Dockerfile, Makefile, HTML, JavaScript

[View on Railway →](https://railway.com/deploy/ai-routing-server)
