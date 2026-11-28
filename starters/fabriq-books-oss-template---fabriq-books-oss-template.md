# Deploy fabriq-books-oss-template on Railway

Fabriq Books accounting app with Postgres (Docker image)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fabriq-books-oss-template)

## About

Fabriq Books is a multi-entity accounting application with ledger, sales/AR, and connections. This template deploys the Docker image `ghcr.io/fabriq-labs/fabriq-books-oss-test:latest` with Postgres. Secrets and defaults are generated automatically.

The app container serves the UI and API together. Postgres is provisioned as a separate Railway service and wired through `DATABASE_URL`. On first boot, `AUTO_SETUP=true` applies schema and seeds a demo admin user so you can sign in and finish onboarding in the browser.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| fabriq-books | `ghcr.io/fabriq-labs/fabriq-books:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `JWT_SECRET` | fabriq-books | (secret) |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters

[View on Railway →](https://railway.com/deploy/fabriq-books-oss-template)
