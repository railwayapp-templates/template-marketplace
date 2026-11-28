# Deploy Openfront Cannabis on Railway

Opensource Dutchie alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-cannabis)

## About

Openfront Cannabis is a self-hostable dispensary menu and operator application. It connects public menu discovery and customer intake with eligibility decisions, POS, register and cash operations, package inventory, receiving, recalls, incidents, and reconciliation. Operation remains subject to licensing, market policy, and approved providers.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-cannabis), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage platform through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
The public root page provides the dispensary menu and customer-intake experience. Public data and operator workspaces are exposed through separate queries and commands.

### Eligibility & Point of Sale
Capture intake and eligibility evidence, create pickup or staff POS carts, allocate packages, and finalize sales through controlled commands.

### Package Inventory & Receiving
Receive regulated packages, record inventory events, manage holds, and track manifests, recalls, and package disposition.

### Cash, Authority & Compliance
Open and close register shifts, record tenders and refunds, approve cash variances, manage authority records, track incidents, and review reconciliation. Integration inbox and outbox records do not constitute state-provider certification.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-cannabis | [openshiporg/openfront-cannabis](https://github.com/openshiporg/openfront-cannabis) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SESSION_SECRET` | openfront-cannabis | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-cannabis | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS

[View on Railway →](https://railway.com/deploy/openfront-cannabis)
