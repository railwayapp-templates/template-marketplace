# Deploy fabriq-docutake-template-src on Railway

AI document intake, receipt & invoice extraction, and QBO sync + Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fabriq-docutake-template-src)

## About

Fabriq Books is an open-source (AGPL-3.0) AI-powered document intake and accounting workspace. In **Docutake** mode (default), you can upload receipts, bills, and PDF invoices, extract structured line items and vendor details using your own AI provider key (BYOK), review and categorize transactions, and sync them to QuickBooks Online.

The app container (`ghcr.io/fabriq-labs/fabriq-books:latest`) serves the frontend UI and API together with health checks on `/health`. PostgreSQL 18 is provisioned as a separate Railway service and wired automatically through `DATABASE_URL`, alongside a persistent `/data/uploads` volume for uploaded receipts and PDFs. On first boot, `AUTO_SETUP=true` initializes the database schema so you can open the public URL, create your Super Admin account on `/setup`, and complete onboarding in the browser.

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
- **Volume:** `/data/uploads`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/fabriq-docutake-template-src)
