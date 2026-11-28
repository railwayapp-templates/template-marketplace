# Deploy Openfront Financial on Railway

Opensource Robinhood alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-financial)

## About

Openfront Financial is a self-hostable portfolio and financial-operations application for paper and reviewed record workflows. Users can explore markets, portfolios, orders, activity, watchlists, and funding records. Operators manage account connections, approvals, compliance records, reporting, and provider observations; the included Alpaca adapter accepts paper-trading credentials only.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-financial), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage reporting, tasks, store settings, transfers, compliance, accounts, portfolio, orders, advisory through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
The public market surface includes `/markets` and `/markets/[symbol]`. Signed-in customer routes cover portfolio, trade, orders, activity, watchlist, and funding; these screens do not imply authorization for live brokerage or bank execution.

### Portfolio & Account Records
Maintain brokerage connections, accounts, positions, assets, prices, snapshots, watchlists, tax lots, dividends, and statements.

### Orders, Transfers & Ledgers
Track orders, fills, transfers, bank-account records, deposits and withdrawals, financial transactions, journals, and postings. Paper or locally recorded activity must not be confused with settled external funds.

### Approval & Provider Governance
Review compliance records, connection consent, provider imports and observations, approval policies, agent proposals, decisions, and execution evidence. Provider connection and sync workflows are restricted to supported paper configurations.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-financial | [openshiporg/openfront-financial](https://github.com/openshiporg/openfront-financial) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SESSION_SECRET` | openfront-financial | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-financial | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL

[View on Railway →](https://railway.com/deploy/openfront-financial)
