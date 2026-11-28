# Deploy Openfront Dealership on Railway

Opensource DealerSocket alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-dealership)

## About

Openfront Dealership is a self-hostable digital showroom and dealership-operations application. Shoppers can explore vehicles, compare options, and submit sales, test-drive, trade-in, finance, or service requests. Teams coordinate inventory, CRM, deal desk, finance records, delivery, service, parts, and accounting.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-dealership), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`. Other references: `SMTP_STORE_LINK`. Defaults: `NODE_ENV=production`, `RAILPACK_NODE_VERSION=22`.

Optional and blank until you configure the provider: `SMTP_FROM`, `SMTP_HOST`, `SMTP_PORT`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage accounting, store settings, crm, deals, test drives, delivery, vehicles, finance, service, overview, analytics, trade ins through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
Public routes include `/inventory`, vehicle details, `/compare`, `/test-drive`, `/trade-in`, `/financing`, `/service`, and customer accounts. Financing intake is a request workflow, not a promise of lender approval.

### Vehicle Inventory & CRM
Track acquisitions, stock, recon work, merchandising versions, pricing, customer identity, lead assignments, interactions, and contact preferences.

### Deal Desk & Finance
Prepare deal pencils, record approvals, financing applications, lender submissions and decisions, finance products, funding cases, and contract packages.

### Delivery & Fixed Operations
Coordinate delivery cases and we-owe items, service appointments and repair orders, labor operations, parts inventory, purchasing, and accounting batches. External lender and accounting responses must be configured and recorded through their workflows.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openfront-dealership | [openshiporg/openfront-dealership](https://github.com/openshiporg/openfront-dealership) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `NODE_ENV` | openfront-dealership | production |
| `SESSION_SECRET` | openfront-dealership | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-dealership | (secret) |
| `RAILPACK_NODE_VERSION` | openfront-dealership | 22 |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm start`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript, PLpgSQL, CSS

[View on Railway →](https://railway.com/deploy/openfront-dealership)
