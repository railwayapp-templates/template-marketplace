# Deploy Openfront Law Firm on Railway

Opensource Clio alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-law-firm)

## About

Openfront Law Firm is a self-hostable legal practice and client-collaboration application. Visitors can explore practice areas and attorneys or request consultations. Firm teams manage intake, conflicts, matters, deadlines, documents, communication, time, expenses, billing, trust records, and scoped client sharing.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-law-firm), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage accounting, branding, portal, time expenses, today, contacts, intake, integrations, team, ai, work, governance through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
Public routes include `/practice-areas`, `/attorneys`, `/consultation`, and customer accounts. The `/portal` and `/portal/share/[shareId]` surfaces provide explicitly granted client collaboration.

### Intake, Conflicts & Matters
Capture intake, track parties, run and resolve conflict reviews, organize matters and teams, and manage ethical walls, calendaring, dockets, and tasks.

### Documents & Client Collaboration
Maintain document versions, communication workflows, portal grants, invitations, and resource-specific client shares.

### Billing, Trust & Governance
Record time, expenses, invoices, retainer workflows, trust transactions, reconciliation, retention, and controlled agent actions. Ledger records do not imply bank movement, legal advice, or professional compliance certification.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openfront-law-firm | [openshiporg/openfront-law-firm](https://github.com/openshiporg/openfront-law-firm) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `SESSION_SECRET` | openfront-law-firm | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-law-firm | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm run start -- -p $PORT`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL, Python

[View on Railway →](https://railway.com/deploy/openfront-law-firm)
