# Deploy Openfront Social on Railway

Opensource Micro.blog alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-social)

## About

Openfront Social is a self-hostable personal publishing application. Creators use a studio to organize a profile, collections, and items, publish their own site, and review publication history. Readers browse published profiles and collections without receiving access to the creator's private workspace.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-social), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage studio through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
Published content uses `/[handle]`, `/[handle]/[collection]`, and `/[handle]/[collection]/[slug]`. Profile publication, collection visibility, and item status determine what becomes public.

### Creator Studio
Manage a personal profile, collections, draft items, publication, archiving, restoration, privacy, destinations, and history at `/dashboard/studio`.

### Publication Snapshots
Publication records preserve content snapshots and provenance. Publication fences coordinate content versions and consent so that a local intent is not confused with an external delivery.

### Destination Consent
External publication jobs require explicit destination consent. An unconfigured provider reports that nothing was sent; connected-account and job records are not proof of active social-network publishing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-social | [openshiporg/openfront-social](https://github.com/openshiporg/openfront-social) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SESSION_SECRET` | openfront-social | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-social | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `next start`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, PLpgSQL, CSS

[View on Railway →](https://railway.com/deploy/openfront-social)
