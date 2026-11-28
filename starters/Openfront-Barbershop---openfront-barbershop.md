# Deploy Openfront Barbershop on Railway

Opensource Booksy alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-barbershop)

## About

Openfront Barbershop is a self-hostable appointment, walk-in, and shop-management application. Customers can browse services and barbers, book visits, and join the queue. Staff manage chairs, schedules, customer records, checkout, packages, inventory, and commissions from the dashboard.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-barbershop), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`. Other references: `SMTP_STORE_LINK`. Defaults: `NEXT_TELEMETRY_DISABLED=1`, `NODE_ENV=production`, `RAILPACK_NODE_VERSION=22`.

Optional and blank until you configure the provider: `SMTP_FROM`, `SMTP_HOST`, `SMTP_PORT`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage customers, booking, store settings, pos, barbershop, queue, staff, services, reports through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
Public pages include `/services`, `/barbers`, `/book`, `/queue`, `/appointment`, and `/account`. Online booking and queue entry connect to shop-scoped operator workflows.

### Appointments & Walk-Ins
Check barber availability, create bookings, manage appointment changes, and seat walk-in queue entries. Staff can track service progress, waivers, waitlists, and no-shows.

### Shop Checkout
Record services and retail sales, cash refunds, package use, tips, commissions, and reconciliation. The registered payment adapter is manual, for payment in person; it does not process online card payments.

### Staff & Inventory
Maintain barber schedules, exceptions, shifts, chairs, practitioner credentials, products, suppliers, and inventory lots. Shop memberships determine the active operating context.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-barbershop | [openshiporg/openfront-barbershop](https://github.com/openshiporg/openfront-barbershop) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `NODE_ENV` | openfront-barbershop | production |
| `SESSION_SECRET` | openfront-barbershop | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-barbershop | (secret) |
| `RAILPACK_NODE_VERSION` | openfront-barbershop | 22 |
| `NEXT_TELEMETRY_DISABLED` | openfront-barbershop | 1 |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `npm run migrate && npm start`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL

[View on Railway →](https://railway.com/deploy/openfront-barbershop)
