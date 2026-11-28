# Deploy production-postgres-guide on Railway

Orders API with Postgres and tested recovery, pooling, and HA runbooks

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/production-postgres-guide)

## About

Deploy a small Node.js orders API beside an official Railway Postgres 18 database. Follow the included runbooks to add backups, point-in-time recovery, PgBouncer connection pooling, and high availability as your application's requirements grow.

The template creates an orders application and a standalone Postgres database connected over Railway's private network. A pre-deploy migration creates the orders table, and an HTTP health check verifies database connectivity. The template generates a fresh API token and database password for every deployment. Orders endpoints require the API token; the health endpoint is public.

Backups, PITR, pooling, and HA are follow-up steps, not pre-enabled template features. Enable them through Railway's database controls using the repository's runbooks. Additional services, storage, and buckets consume billable resources. Manual volume backups and backup schedules require a Pro workspace.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| orders | [WillRaphaelson/railway-production-postgres](https://github.com/WillRaphaelson/railway-production-postgres) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | postgres | railway |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `PORT` | orders | 3000 |
| `NODE_ENV` | orders | production |
| `API_TOKEN` | orders | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm start`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** JavaScript, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/production-postgres-guide)
