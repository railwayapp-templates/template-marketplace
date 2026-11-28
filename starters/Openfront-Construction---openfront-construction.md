# Deploy Openfront Construction on Railway

Opensource Procore alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-construction)

## About

Openfront Construction is a self-hostable construction project and company-operations application. Prospective clients can explore services and request work, while project participants use scoped portal access. Teams manage preconstruction, contracts, budgets, procurement, execution, field records, documents, safety, billing, and approvals.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-construction), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage pipeline, projects, store settings, setup, service requests, portfolio through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
Public routes cover services, project portfolios, `/start-a-project`, estimates, bids, RFPs, and customer request accounts. The `/portal` surface provides project-specific collaboration rather than unrestricted dashboard access.

### Project Workspaces
Organize project teams, schedules, preconstruction, contracts, financials, procurement, execution, field activity, and reporting.

### Documents & Controlled Approvals
Manage documents, invitations, approval policies and decisions, project records, and participant portal workflows.

### Client Requests & Delivery
Capture public intake and service requests, expose customer request status, and route workflow events through an outbox. Payment or webhook configuration must be supplied separately from the project record itself.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-construction | [openshiporg/openfront-construction](https://github.com/openshiporg/openfront-construction) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SESSION_SECRET` | openfront-construction | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-construction | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `npm run start -- -p $PORT`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL

[View on Railway →](https://railway.com/deploy/openfront-construction)
