# Deploy Openfront Collectibles on Railway

Opensource collectibles store based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-collectibles)

## About

Openfront Collectibles is a self-hostable catalog and discovery application for unique physical specimens. Operators can organize inventory, condition, grading, provenance, and listing records, while collectors browse published items and follow merchant-owned detail handoffs. Collectible checkout, bidding, offers, payouts, and settlement are not launch-ready.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-collectibles), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage collectible commerce, gift cards, regions, currencies, collectors, products, product categories, evidence, price lists, invoices, catalog, discounts through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
Country-scoped storefront pages expose catalog browsing and collectible handoffs at `/[countryCode]/collectibles/handoff/[listingId]`. Public observation projections preserve evidence sources and review states rather than presenting provenance or grading as a software guarantee.

### Catalog & Specimens
Separate catalog definitions from individual specimens, identifiers, custody, inventory units, locations, condition observations, and media.

### Grading & Provenance Evidence
Maintain grading-company references, reported grades, certificate references, provenance events, and valuation observations with source and confidence information.

### Listing Preparation & Discovery
Prepare specimens, manage collectible listing records, and publish read-only discovery projections. Auction, consignment, buylist, and offer records are not evidence of completed money movement or active bidding.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-collectibles | [openshiporg/openfront-collectibles](https://github.com/openshiporg/openfront-collectibles) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SESSION_SECRET` | openfront-collectibles | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-collectibles | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL

[View on Railway →](https://railway.com/deploy/openfront-collectibles)
