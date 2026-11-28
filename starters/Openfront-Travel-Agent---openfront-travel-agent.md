# Deploy Openfront Travel Agent on Railway

Opensource Travefy alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-travel-agent)

## About

Openfront Travel Agent is a self-hostable back office and client site for independent travel advisors and small host agencies. Advisors turn inquiries into proposals, book supplier components, collect client payments, and track supplier commission through to receipt.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-travel-agent), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. After deployment, open `/dashboard/init` to create the first admin, then load the complete or basic setup template from the sidebar.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`. Other references: `SMTP_STORE_LINK`. Defaults: `NODE_ENV=production`, `PUBLIC_SIGNUPS_ALLOWED=false`.

Optional and blank until you configure the provider: `NEXT_PUBLIC_STRIPE_KEY`, `SMTP_FROM`, `SMTP_HOST`, `SMTP_PASSWORD`, `SMTP_PORT`, `SMTP_USER`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.

The app gets a Railway-generated public domain on port 8080. No custom domains are included.

### Admin Dashboard
A trip workspace covers overview, travelers, proposals, components, itinerary, payments, client funds, commissions, documents, and tasks. Staff also work from Inquiries, Approvals, Commissions boards, Clients and travelers, Suppliers, Invoices, Tasks, Payment providers, and Settings.

### Client Pages
Visitors browse destinations and send an inquiry. Clients open a private proposal link, choose an option and accept it with their name, view the itinerary, and pay invoices by card through Stripe. A booking lookup finds a trip by email and code.

### Trips, Proposals & Bookings
- Proposals with options and line items that become trip components on acceptance.
- Supplier components (hotels, cruises, tours, flights, transfers, rail, insurance) with confirmation numbers and payment schedules.
- Day-by-day itineraries.

### Client Funds & Commissions
- Client invoices and a per-trip client funds ledger that can never go below zero.
- Expected, invoiced, received, short-paid, and written-off supplier commission, with an append-only advisor commission ledger.
- Refunds to the original card payment, with manager approval above a threshold.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openfront-travel-agent | [openshiporg/openfront-travel-agent](https://github.com/openshiporg/openfront-travel-agent) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `NODE_ENV` | openfront-travel-agent | production |
| `SMTP_USER` | openfront-travel-agent | (secret) |
| `SMTP_PASSWORD` | openfront-travel-agent | (secret) |
| `SESSION_SECRET` | openfront-travel-agent | (secret) |
| `STRIPE_SECRET_KEY` | openfront-travel-agent | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-travel-agent | (secret) |
| `STRIPE_WEBHOOK_SECRET` | openfront-travel-agent | (secret) |
| `PUBLIC_SIGNUPS_ALLOWED` | openfront-travel-agent | false |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS

[View on Railway →](https://railway.com/deploy/openfront-travel-agent)
