# Deploy Openfront Grocery on Railway

Opensource Instacart alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-grocery)

## About

Openfront Grocery is a self-hostable grocery storefront and store-operations platform. Shoppers can browse departments and products, build carts and lists, choose pickup or delivery, and manage orders and subscriptions. Store teams use the dashboard for merchandising, fresh inventory, purchasing, picking, substitutions, handoff, payments, and customer service.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-grocery), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`. Other references: `NEXT_PUBLIC_SITE_URL`. Defaults: `NODE_ENV=production`, `PUBLIC_SIGNUPS_ALLOWED=false`, `PUBLIC_STORE_ID=store_juniper`, `STRIPE_ENABLED=false`, `TRUSTED_PROXY=true`.

Optional and blank until you configure the provider: `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`, `SMTP_FROM`, `SMTP_HOST`, `SMTP_PASSWORD`, `SMTP_PORT`, `SMTP_USER`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage products, departments, orders, customers, suppliers, and purchasing. Dedicated workspaces cover inventory, fulfillment, pickup, delivery, payments, merchandising, subscriptions, communications, staff, and reports.

### Storefront
Shoppers can browse products, departments, and deals, manage a cart, and check out for pickup or delivery. Account pages include orders, addresses, profile, and privacy requests. Shopping lists, favorites, and recurring subscriptions support repeat shopping.

### Fresh Inventory & Purchasing
- Lot inventory, stock movements, adjustments, counts, expiry, and recalls.
- Case conversion and product-information version records.
- Supplier records, purchase-order drafts, receiving, invoices, and credits.
- Inventory allocations linked to order lines.

### Pickup, Delivery & Substitutions
Pickup and delivery slots track fulfillment capacity. Staff manage picking, substitutions, packing, curbside check-in, parking, handoff, delivery routes, and returned-delivery rescheduling. Order-line fulfillment and settlement records preserve actual quantities and substitution outcomes.

### Payments & Customer Retention
Stripe is the built-in public checkout adapter when enabled and configured. Payment sessions, signed webhook events, refunds, settlement matching, and financial closes support payment operations. Coupons, loyalty records, notification preferences, and subscriptions support customer retention.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openfront-grocery | [openshiporg/openfront-grocery](https://github.com/openshiporg/openfront-grocery) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `NODE_ENV` | openfront-grocery | production |
| `SMTP_USER` | openfront-grocery | (secret) |
| `SMTP_PASSWORD` | openfront-grocery | (secret) |
| `TRUSTED_PROXY` | openfront-grocery | true |
| `SESSION_SECRET` | openfront-grocery | (secret) |
| `STRIPE_ENABLED` | openfront-grocery | false |
| `PUBLIC_STORE_ID` | openfront-grocery | store_juniper |
| `STRIPE_SECRET_KEY` | openfront-grocery | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-grocery | (secret) |
| `STRIPE_WEBHOOK_SECRET` | openfront-grocery | (secret) |
| `PUBLIC_SIGNUPS_ALLOWED` | openfront-grocery | false |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript, PLpgSQL, CSS

[View on Railway →](https://railway.com/deploy/openfront-grocery)
