# Deploy Openfront Rideshare on Railway

Opensource Uber alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-rideshare)

## About

Openfront Rideshare is a self-hostable ride-booking and fleet-operations application for independent drivers and fleets. Riders can discover services, request quotes and rides, and review trip status. Operators manage drivers, dispatch, trip transitions, support, safety records, and manual payment records.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-rideshare), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage settings, drivers, dispatch, safety, my driving, finance, trips through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
The public service surface connects `/book`, ride confirmation pages at `/rides/[confirmationCode]`, and rider accounts with request status and trip history. Private trip access uses request proofs or trip tokens rather than confirmation codes alone.

### Quotes, Requests & Dispatch
Define service areas, availability, fare rules, and ride services; create quotes and requests, offer rides to drivers, accept or decline offers, and transition trips.

### Driver & Fleet Operations
Maintain fleet memberships, drivers, vehicles, compliance documents, policies, and driver workspaces.

### Support, Safety & Finance
Record cancellations, messages, reviews, support cases, safety incidents, payment observations, refunds, ledger entries, and payouts. The included payment adapter is manual; mapping and notification implementations do not establish live automated dispatch or payment-provider service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openfront-rideshare | [openshiporg/openfront-rideshare](https://github.com/openshiporg/openfront-rideshare) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `SESSION_SECRET` | openfront-rideshare | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-rideshare | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript, PLpgSQL, CSS

[View on Railway →](https://railway.com/deploy/openfront-rideshare)
