# Deploy Openfront Hotel on Railway

Opensource Cloudbeds alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-hotel)

## About

Openfront Hotel is a self-hostable hotel property-management and direct-booking application. Guests can browse rooms, compare stay quotes, book direct, and review their booking and folio. Staff use the dashboard for reservations, room assignments, rates, housekeeping, maintenance, guest bills, and daily hotel operations.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-hotel), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `HOTEL_DATA_ENCRYPTION_KEY`, `HOTEL_QUOTE_SECRET`, `SESSION_SECRET`. Other references: `NEXTAUTH_URL`, `NEXT_PUBLIC_SITE_URL`. Defaults: `NODE_ENV=production`, `PUBLIC_SIGNUPS_ALLOWED=false`, `STRIPE_ENABLED=false`.

Optional and blank until you configure the provider: `SMTP_FROM`, `SMTP_HOST`, `SMTP_PASSWORD`, `SMTP_PORT`, `SMTP_USER`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage reservations, room types, physical rooms, rates, guests, and payment providers. Dedicated workspaces cover the front desk, housekeeping, maintenance, folios, cashier work, receivables, groups, and reporting.

### Storefront
Guests can browse rooms, choose dates and guest counts, get a stay quote, and book direct. Booking lookup and guest account screens provide access to booking details, folios, cancellation, and modification requests. Public pages cover amenities, gallery, location, policies, and contact.

### Reservations & Room Inventory
Room types, physical rooms, nightly inventory, rate plans, and seasonal rates are separate records. Staff can create and amend bookings, assign rooms, check guests in and out, and manage group blocks and allocations.

### Folios & Payments
Folios record charges, payments, and reversals. Staff workflows include payment recording, refund requests, cashier operations, receivables, and night audit. Stripe and PayPal adapters are included; enabled state and encrypted credentials are configured in dashboard payment-provider records.

### Housekeeping & Property Operations
Track cleaning tasks, room operational status, and maintenance requests. Business dates, night-audit runs, daily metrics, audit events, and an outbox support property operations. Channel records and configured HTTP exchange are available; they are not native Booking.com or Expedia adapters.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openfront-hotel | [openshiporg/openfront-hotel](https://github.com/openshiporg/openfront-hotel) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `NODE_ENV` | openfront-hotel | production |
| `SMTP_USER` | openfront-hotel | (secret) |
| `SMTP_PASSWORD` | openfront-hotel | (secret) |
| `SESSION_SECRET` | openfront-hotel | (secret) |
| `STRIPE_ENABLED` | openfront-hotel | false |
| `STRIPE_SECRET_KEY` | openfront-hotel | (secret) |
| `HOTEL_QUOTE_SECRET` | openfront-hotel | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-hotel | (secret) |
| `STRIPE_WEBHOOK_SECRET` | openfront-hotel | (secret) |
| `PUBLIC_SIGNUPS_ALLOWED` | openfront-hotel | false |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL

[View on Railway →](https://railway.com/deploy/openfront-hotel)
