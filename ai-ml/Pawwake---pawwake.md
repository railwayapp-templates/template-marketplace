# Deploy Pawwake on Railway

Give your AI long-term memory, across any OpenAI-compatible client

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pawwake)

## About

Pawwake is an open-source memory gateway for AI chat. It sits between an OpenAI-compatible chat client and an OpenAI-compatible LLM API, extracts durable facts from conversations, and retrieves relevant memories in later chats across sessions and apps.

This template deploys two services: the Pawwake gateway, built from the public GitHub repository with its Dockerfile, and PostgreSQL with the pgvector extension on a persistent volume. DATABASE_URL is wired automatically, while DASHBOARD_PASSWORD, GATEWAY_SECRET, and SESSION_SECRET are generated at deploy time.

Once the services are live, copy DASHBOARD_PASSWORD and GATEWAY_SECRET from the pawwake service's Variables tab. Sign in at /dashboard, then enter your LLM API base URL, API key, and default model under Settings.

Railway bills by usage. A two-day idle test used about $0.23 in Railway resources, equivalent to roughly $3.4 per month. Actual usage varies, and LLM API charges are separate.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pawwake | [garan0613/pawwake](https://github.com/garan0613/pawwake) | Web service |
| postgresql | `pgvector/pgvector:0.8.7-pg16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | pawwake | 8080 | Internal HTTP port used by Pawwake on Railway. Keep the default value 8080. |
| `DATABASE_URL` | pawwake | - | Private PostgreSQL connection string assembled from the bundled database service. Keep the generated service reference unchanged. |
| `GATEWAY_SECRET` | pawwake | (secret) | Random secret used to authenticate API and MCP requests. Generated automatically; copy it only to trusted clients. |
| `MEMORY_ENABLED` | pawwake | true | Enables persistent memory storage and retrieval. Keep true for the standard Pawwake deployment. |
| `SESSION_SECRET` | pawwake | (secret) | Random secret used to sign dashboard session cookies. Generated automatically; keep it stable and private. |
| `DASHBOARD_PASSWORD` | pawwake | (secret) | Password for signing in to the Pawwake dashboard. Generated automatically; store it securely. |
| `POSTGRES_DB` | postgresql | pawwake | Name of the PostgreSQL database created for Pawwake. Keep the default unless you also update the app connection string. |
| `POSTGRES_USER` | postgresql | (secret) | PostgreSQL user created for Pawwake. Keep the default unless you also update the app connection string. |
| `POSTGRES_PASSWORD` | postgresql | (secret) | Random password for the bundled PostgreSQL database. Generated automatically; keep it private. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Python, JavaScript, HTML, CSS, Dockerfile

[View on Railway →](https://railway.com/deploy/pawwake)
