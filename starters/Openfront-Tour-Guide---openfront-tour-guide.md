# Deploy Openfront Tour Guide on Railway

Opensource FareHarbor alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-tour-guide)

## About

Openfront Tour Guide is a self-hostable booking and operations application for tour and activity operators. Guests book scheduled departures online, sign waivers, and check in; staff assign guides and equipment, handle weather cancellations, and settle money with guests, guides, and resellers.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-tour-guide), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. After deployment, open `/dashboard/init` to create the first admin, then load the complete or basic setup template from the sidebar.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`. Other references: `SMTP_STORE_LINK`. Defaults: `NODE_ENV=production`, `PUBLIC_SIGNUPS_ALLOWED=false`.

Optional and blank until you configure the provider: `NEXT_PUBLIC_STRIPE_KEY`, `SMTP_FROM`, `SMTP_HOST`, `SMTP_PASSWORD`, `SMTP_PORT`, `SMTP_USER`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.

The app gets a Railway-generated public domain on port 8080. No custom domains are included.

### Admin Dashboard
Staff work from Today, Calendar, Bookings (status tabs and refunds), a mobile check-in manifest, Guides, and screens for Tours, Waivers, Promo codes, Resources, Channels, Customers, Payment providers, and Settings.

### Storefront
Guests browse tours, pick a date, choose ticket quantities and add-ons, hold seats on a timer, enter participant names, and pay by card through Stripe. The confirmation shows the booking code, meeting point, and waiver links. Guests can look up and cancel a booking under the stored policy.

### Departures & Capacity
- Schedules generate departures with live booked, held, and remaining seats.
- Seat holds expire after 10 minutes; every booking takes a lock on the departure.
- Guide and vehicle or boat assignment with overlap and certification checks.

### Money & Channels
- Bookings snapshot prices, add-ons, tax, discounts, and the cancellation policy.
- Refunds follow the stored policy; weather cancellations refund in full.
- Reseller channel bookings and statements, guide payouts, and promo codes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-tour-guide | [openshiporg/openfront-tour-guide](https://github.com/openshiporg/openfront-tour-guide) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `NODE_ENV` | openfront-tour-guide | production |
| `SMTP_USER` | openfront-tour-guide | (secret) |
| `SMTP_PASSWORD` | openfront-tour-guide | (secret) |
| `SESSION_SECRET` | openfront-tour-guide | (secret) |
| `STRIPE_SECRET_KEY` | openfront-tour-guide | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-tour-guide | (secret) |
| `STRIPE_WEBHOOK_SECRET` | openfront-tour-guide | (secret) |
| `PUBLIC_SIGNUPS_ALLOWED` | openfront-tour-guide | false |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS

[View on Railway →](https://railway.com/deploy/openfront-tour-guide)
