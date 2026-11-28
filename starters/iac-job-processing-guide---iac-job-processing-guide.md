# Deploy iac-job-processing-guide on Railway

Deploy and Host a web API, Postgres, worker, and cron job with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/iac-job-processing-guide)

## About

Deploy a Node.js web API, PostgreSQL, a background worker, and a daily summary cron service together on Railway.

The web API accepts empty demonstration jobs at POST /jobs. A worker atomically marks jobs complete in PostgreSQL; GET /jobs/ID reports their state. The summary service logs completed job count daily at 02:00 UTC and exits. All three application services connect through the database's private DATABASE_URL reference.

The repository includes .railway/railway.ts so you can inspect and manage the stack's desired configuration through Railway Infrastructure as Code. Template deployment provisions the captured project configuration; it does not require running the authoring file yourself.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| worker | [WillRaphaelson/railway-iac-job-processing](https://github.com/WillRaphaelson/railway-iac-job-processing) | Worker |
| summary | [WillRaphaelson/railway-iac-job-processing](https://github.com/WillRaphaelson/railway-iac-job-processing) | Worker |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| web | [WillRaphaelson/railway-iac-job-processing](https://github.com/WillRaphaelson/railway-iac-job-processing) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `NODE_ENV` | worker | production |
| `NODE_ENV` | summary | production |
| `POSTGRES_DB` | postgres | railway |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `NODE_ENV` | web | production |

## Configuration

- **Start command:** `npm run worker`
- **Start command:** `npm run summary`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm run web`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/iac-job-processing-guide)
