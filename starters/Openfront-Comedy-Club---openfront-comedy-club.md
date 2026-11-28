# Deploy Openfront Comedy Club on Railway

Opensource SeatEngine alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-comedy-club)

## About

Openfront Comedy Club is a self-hostable application for comedy clubs. Guests browse upcoming shows, choose a ticket tier or a table, and pay online. Club staff run the show calendar, lineups, door check-in, table seating, food and drink checks with a two-item minimum, comedian pay and the nightly close.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-comedy-club), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. After deployment, open `/dashboard/init` to create the first admin, then run setup from the sidebar card.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET` and `CRON_SECRET`. `NEXT_PUBLIC_APP_URL`, `STOREFRONT_URL` and `SMTP_STORE_LINK` use the service's public domain.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Tonight (door check-in, seating, checks and running order), Shows, Orders, Approvals, Lineups and talent, Open mic, Floor and menu, Payouts, Reports, Promo codes, Customers, Payment providers and Settings.

### Storefront
Upcoming shows, a show page with the lineup and a tier or table choice, checkout with a hold timer, order confirmation with ticket codes, find-my-order lookup with self-cancel, and open mic signup.

### Calendar, Lineups & Talent
Weekly show templates, headliner runs, open mic nights with a lottery, and lineups with host, opener, feature and headliner. Each comedian's fee is copied onto the slot when booked.

### Tickets, Seating & Checks
Price tiers with server-owned capacity, 10-minute holds, promo codes and comps. Door scans never admit twice. Parties are seated at tables, and checks enforce the per-guest minimum at close.

### Payouts & Settlement
Closing the night creates comedian payouts and a settlement covering tickets, fees, discounts, refunds, food and drink, tips and talent cost.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openfront-comedy-club | [openshiporg/openfront-comedy-club](https://github.com/openshiporg/openfront-comedy-club) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `NODE_ENV` | openfront-comedy-club | production |
| `SMTP_USER` | openfront-comedy-club | (secret) |
| `CRON_SECRET` | openfront-comedy-club | (secret) |
| `SMTP_PASSWORD` | openfront-comedy-club | (secret) |
| `SESSION_SECRET` | openfront-comedy-club | (secret) |
| `STRIPE_SECRET_KEY` | openfront-comedy-club | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-comedy-club | (secret) |
| `STRIPE_WEBHOOK_SECRET` | openfront-comedy-club | (secret) |
| `PUBLIC_SIGNUPS_ALLOWED` | openfront-comedy-club | false |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS

[View on Railway →](https://railway.com/deploy/openfront-comedy-club)
