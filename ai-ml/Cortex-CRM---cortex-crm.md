# Deploy Cortex CRM on Railway

Open-source, self-hosted AI CRM that builds the modules you ask for

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cortex-crm)

## About

Cortex CRM is an open-source (AGPL-3.0), self-hosted AI CRM that adapts to the way your business works. It comes with contacts, companies, deals, tasks and dashboards, and when you need something more you just ask for it in plain language: "add a contracts module with renewal reminders", "when a deal is won, create an onboarding task". The AI engine plans the change, tests it in a sandbox and waits for your approval before anything goes live. Think of it as a self-hosted alternative to Salesforce or HubSpot that you reshape without writing code. It speaks seven languages: English, Spanish, Brazilian Portuguese, French, German, Italian and Japanese.

This template deploys the whole stack in one click, with nothing to fill in. Two Node.js 24 services are built from the same Docker image: `Cortex` serves the web app and the REST API, and `Worker` runs background jobs (the AI pipeline, scheduled automations and webhooks). PostgreSQL 18 holds the data (even the job queue lives there, so there is no Redis to manage) and a private Railway Bucket stores file attachments, always served through the app with its permission checks. A small `CI` service, with no variables and no public domain, is used by the optional source-code engine to test code changes. Every organization is isolated with PostgreSQL Row-Level Security, services talk over Railway's private network, and both app services expose a health check at `/api/health`. Secrets are generated on each deploy with template functions, database migrations run on boot, and AI provider keys are stored encrypted with AES-256-GCM.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Worker | [CortexVed/cortex-crm](https://github.com/CortexVed/cortex-crm) | Worker |
| Cortex | [CortexVed/cortex-crm](https://github.com/CortexVed/cortex-crm) | Web service |
| CI | [CortexVed/cortex-crm](https://github.com/CortexVed/cortex-crm) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `S3_SECRET_ACCESS_KEY` | Worker | (secret) |
| `S3_SECRET_ACCESS_KEY` | Cortex | (secret) |
| `PLATFORM_ADMIN_SETUP_TOKEN` | Cortex | (secret) |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `node --enable-source-maps dist/server/index.js --role=worker`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `node --enable-source-maps dist/server/index.js --role=ci`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** TypeScript, HTML, CSS, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/cortex-crm)
