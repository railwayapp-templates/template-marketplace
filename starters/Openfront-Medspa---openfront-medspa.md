# Deploy Openfront Medspa on Railway

Opensource Aesthetic Record alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-medspa)

## About

Openfront Med Spa is a self-hostable medical-aesthetics booking and practice-operations application. Clients can discover services and providers, book appointments, and manage visits. Practice teams coordinate scheduling, intake, treatment plans, consent, clinical records, checkout, inventory, memberships, packages, and commissions.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-medspa), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage commissions, clients, storefront, appointments, catalog, resources, schedules, checkout, engagement, integrations, inventory, benefits through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
Public routes include `/services`, `/providers`, `/book`, `/appointments`, `/account`, gift cards, gallery, and reviews. Appointment and treatment-plan journeys connect client booking to practice workflows.

### Scheduling & Practice Operations
Coordinate provider availability, resources, appointment reservations, waitlists, clients, checkout, retail sales, and reports.

### Treatment & Clinical Authority
Manage consultations, treatment plans, clinical orders, provider credentials and authorization, consent versions, treatment sessions, administrations, and signed records. Clinical execution remains subject to recorded authority and readiness checks.

### Inventory & Client Retention
Track inventory custody, lots, receiving, recalls, packages, memberships, loyalty, follow-up, incidents, and commissions. Medical use requires jurisdiction-specific clinical policy, approved infrastructure, and professional review.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-medspa | [openshiporg/openfront-medspa](https://github.com/openshiporg/openfront-medspa) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SESSION_SECRET` | openfront-medspa | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-medspa | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL

[View on Railway →](https://railway.com/deploy/openfront-medspa)
