# Deploy Openfront Concerts on Railway

Opensource Ticketmaster alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-concerts)

## About

Openfront Concerts is a self-hostable ticketing, artist-deal and settlement application for an independent promoter that runs its own venues and promotes at partner venues. Fans browse upcoming events, hold general admission or reserved seats, and pay online. Promoter staff book artists, price events, run the box office and door, and settle each show.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-concerts), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. After deployment, open `/dashboard/init` to create the first admin, then run setup from the sidebar card.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`. `NEXT_PUBLIC_APP_URL` and `SMTP_STORE_LINK` use the service's public domain.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Events (overview, billing, pricing, seating map, orders, expenses, settlement), Calendar and holds, Deals with a calculator preview, Box office, Door scan, Settlements, Venues and seating charts, Artists and tours, Orders, Promo codes, Customers, Payment providers and Settings.

### Storefront
Upcoming events, an event page with general admission quantity or a seat grid, a hold with timer, card payment, confirmation with order and ticket codes, order lookup by email and order number, and ticket transfer.

### Holds, Offers & Deals
Ranked date holds with challenge and confirm, offers (flat guarantee, versus, plus, door deal) whose accepted terms are frozen, artist deposits and event expenses.

### Pricing, Seating & Tickets
Price levels with phases, published seating charts, production holds, 10-minute customer holds under a per-event lock, presale and promo codes, and ticket transfer that voids the old token.

### Settlement
Merch and bar sales, a computed settlement worksheet with adjustments and sign-off, and artist payments. Refunds above a threshold need approval from a second user.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openfront-concerts | [openshiporg/openfront-concerts](https://github.com/openshiporg/openfront-concerts) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `NODE_ENV` | openfront-concerts | production |
| `SMTP_USER` | openfront-concerts | (secret) |
| `SMTP_PASSWORD` | openfront-concerts | (secret) |
| `SESSION_SECRET` | openfront-concerts | (secret) |
| `STRIPE_SECRET_KEY` | openfront-concerts | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-concerts | (secret) |
| `STRIPE_WEBHOOK_SECRET` | openfront-concerts | (secret) |
| `PUBLIC_SIGNUPS_ALLOWED` | openfront-concerts | false |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS

[View on Railway →](https://railway.com/deploy/openfront-concerts)
