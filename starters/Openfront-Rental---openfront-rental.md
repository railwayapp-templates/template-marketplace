# Deploy Openfront Rental on Railway

Opensource Guesty alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-rental)

## About

Openfront Rental is a self-hostable platform for professional short-term accommodation managers. Guests can search stays, request quotes, reserve accommodation, sign agreements, and review private trip information. Hosts use the dashboard for properties, listings, calendars, pricing, reservations, guest messages, property tasks, payments, and owner statements.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-rental), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`. Other references: `NEXT_PUBLIC_APP_URL`. Defaults: `NODE_ENV=production`, `PUBLIC_SIGNUPS_ALLOWED=false`, `STRIPE_ENABLED=false`.

Optional and blank until you configure the provider: `SMTP_FROM`, `SMTP_HOST`, `SMTP_PASSWORD`, `SMTP_PORT`, `SMTP_USER`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage properties, accommodation units, listings, calendar blocks, pricing, reservations, guests, and agreements. Host workspaces also cover messages, property tasks, reviews, channels, payment records, payouts, owner statements, and reports.

### Storefront
Guests can search published stays, view listing details, browse collections, compare properties, and request a quote for dates and guest counts. Quote checkout leads to reservations; private trip, agreement, and message links support the guest journey.

### Reservations, Pricing & Agreements
Rates, seasonal rates, fees, taxes, cancellation policies, and house rules define stay terms. Quotes and reservation lines preserve accepted stay details. Host commands support reservation transitions, amendments, unit reassignment, cancellation requests, and agreement signing.

### Host Operations & Owner Accounting
Properties, units, calendar blocks, and property tasks support accommodation operations. Hosts can manage inbox conversations and review moderation. Owner assignments, statements, statement lines, payout records, security deposits, and damage claims keep financial and ownership records linked to stays; these records are not an external payout or deposit-custody service.

### Payments & Calendar Exchange
Manual payments are recorded by authorized hosts. The Stripe card adapter is explicitly test-mode only and rejects live-mode payments. Refund review and provider-attempt reconciliation are separate host workflows. Direct and iCalendar adapters support calendar exchange; no native OTA adapter is registered.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openfront-rental | [openshiporg/openfront-rental](https://github.com/openshiporg/openfront-rental) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `NODE_ENV` | openfront-rental | production |
| `SMTP_USER` | openfront-rental | (secret) |
| `SMTP_PASSWORD` | openfront-rental | (secret) |
| `SESSION_SECRET` | openfront-rental | (secret) |
| `STRIPE_ENABLED` | openfront-rental | false |
| `STRIPE_SECRET_KEY` | openfront-rental | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-rental | (secret) |
| `STRIPE_WEBHOOK_SECRET` | openfront-rental | (secret) |
| `PUBLIC_SIGNUPS_ALLOWED` | openfront-rental | false |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL

[View on Railway →](https://railway.com/deploy/openfront-rental)
