# Deploy Openfront Real Estate on Railway

Opensource Placester alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-real-estate)

## About

Openfront Real Estate is a self-hostable property-listing and brokerage-operations application. Visitors can explore properties and request information or showings. Brokerage teams manage listings, leads, showings, offers, deals, documents, tasks, and commission records.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-realestate), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`. Defaults: `NEXT_TELEMETRY_DISABLED=1`, `NODE_ENV=production`, `RAILPACK_NODE_VERSION=22`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage pipeline, leads, listings, store settings, showings, operations, people, reports through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
The public site exposes property discovery and `/listings/[slug]`, with inquiries, showing requests, saved discovery, and customer account workflows.

### Listings & Lead Relationships
Manage properties and media, capture inquiries, route leads, and track activities, saved searches, alerts, and agent tasks.

### Showings & Transactions
Request and schedule showings, collect feedback, manage offers and counteroffers, and coordinate deal stages, documents, inspections, and milestones.

### Brokerage Records
Maintain brokerage memberships, publication and representation authority, attributable document evidence, commission ledger entries, and retention records. Feed and syndication records do not by themselves establish an external MLS connection.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-real-estate | [openshiporg/openfront-realestate](https://github.com/openshiporg/openfront-realestate) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `NODE_ENV` | openfront-real-estate | production |
| `SESSION_SECRET` | openfront-real-estate | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-real-estate | (secret) |
| `RAILPACK_NODE_VERSION` | openfront-real-estate | 22 |
| `NEXT_TELEMETRY_DISABLED` | openfront-real-estate | 1 |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `next start`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL

[View on Railway →](https://railway.com/deploy/openfront-real-estate)
