# Deploy Openfront Salon on Railway

Opensource GlossGenius alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-salon)

## About

Openfront Salon is a self-hostable booking and salon-operations application. Clients can explore services and stylists, book appointments, and manage their visits. Salon teams use the dashboard for scheduling, client history, checkout, retail inventory, memberships, packages, and commissions.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-salon), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`. Defaults: `NODE_ENV=production`, `PUBLIC_SIGNUPS_ALLOWED=false`, `RAILPACK_NODE_VERSION=22`.

Optional and blank until you configure the provider: `SMTP_FROM`, `SMTP_HOST`, `SMTP_PORT`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage commissions, clients, appointments, catalog, resources, store settings, schedules, checkout, engagement, integrations, inventory, benefits through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
Clients can browse `/services` and `/stylists`, book at `/book`, and view appointments and accounts. Gift-card, gallery, team, and review pages round out the public site.

### Appointments & Scheduling
Coordinate stylist schedules, resources, appointment segments, deposits, and waitlists. Appointment transitions and schedule revisions are handled by dedicated workflow commands.

### Checkout & Client Retention
Complete appointment checkout, record retail sales, redeem packages, and manage memberships, points, referrals, and gift cards. Reversal, gratuity, and commission records preserve financial history.

### Client Care
Maintain client notes, color formulas, and consultation submissions. Consultation review uses a separate care-record permission rather than assuming every salon manager can read it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-salon | [openshiporg/openfront-salon](https://github.com/openshiporg/openfront-salon) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `NODE_ENV` | openfront-salon | production |
| `SESSION_SECRET` | openfront-salon | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-salon | (secret) |
| `RAILPACK_NODE_VERSION` | openfront-salon | 22 |
| `PUBLIC_SIGNUPS_ALLOWED` | openfront-salon | false |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL

[View on Railway →](https://railway.com/deploy/openfront-salon)
