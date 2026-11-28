# Deploy Openfront Sportsbook on Railway

Opensource Kambi alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-sportsbook)

## About

Openfront Sportsbook is a self-hostable sportsbook development and operator application. Customer screens cover sports, events, markets, betslips, accounts, wallets, and wager history. Operators manage trading, risk, grading, settlement, finance, responsible gaming, compliance, and provider workflows. Sandbox use is not authorization to accept real-money wagers.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-sportsbook), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage platform through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
Public routes include `/sports/[sport]/[competition]`, `/events/[event]`, `/betslip`, promotions, and account pages for bets, wallet, limits, disputes, and responsible play.

### Sports Catalog & Wagering
Manage sports, competitions, events, markets, selections, prices, quotes, betslips, wagers, and immutable wager terms.

### Trading, Risk & Settlement
Operate trading and exposure workspaces, record results and grading, settle and resettle wagers, and manage journal entries, holds, reconciliation, and recovery.

### Safer Play & Provider Operations
Manage identity and location evidence, player limits, self-exclusion, approvals, incidents, support, provider inbox/outbox, retries, and dead letters. Production use requires licences, approved providers, legal review, and jurisdiction-specific controls.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-sportsbook | [openshiporg/openfront-sportsbook](https://github.com/openshiporg/openfront-sportsbook) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SESSION_SECRET` | openfront-sportsbook | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-sportsbook | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, PLpgSQL, CSS

[View on Railway →](https://railway.com/deploy/openfront-sportsbook)
