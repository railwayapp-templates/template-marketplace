# Deploy Openfront Convenience on Railway

Opensource Modisoft alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-convenience)

## About

Openfront Convenience is a self-hostable convenience-store retail and operations application. Customers can browse a local catalog and prepare a basket, while staff manage POS, registers, cash, pricing, purchasing, inventory, prepared food, restricted sales, reconciliation, and reporting.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-convenience), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage platform through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
The local shopping surface includes `/shop`, product detail, `/basket`, `/checkout`, and `/account`. Catalog publication and checkout operate alongside the store's product, stock, and restricted-sale rules.

### Store Retail & Cash
Manage POS sales, tenders, refunds, registers, shifts, cash movements, store-day records, bank deposits, and reconciliation.

### Catalog, Purchasing & Inventory
Maintain products, variants, barcodes, tax categories, price books, promotions, loyalty, vendors, purchase orders, receiving, lots, counts, transfers, and waste.

### Specialized Store Operations
Dedicated workspaces cover prepared food, restricted sales, fuel, lottery, money services, exports, exceptions, and recovery. Provider and hardware activation require separate operator configuration; these workspaces are not certifications for regulated services.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-convenience | [openshiporg/openfront-convenience](https://github.com/openshiporg/openfront-convenience) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SESSION_SECRET` | openfront-convenience | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-convenience | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `npm run start`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, PLpgSQL, CSS, Shell

[View on Railway →](https://railway.com/deploy/openfront-convenience)
