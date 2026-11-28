# Deploy RackPatch on Railway

Open-source data center cabling plan, install, verify, and handover.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rackpatch)

## About

RackPatch is an open-source Community Edition app for data center cabling teams to import cable plans, track installation, compare multi-vendor neighbor evidence (LLDP/CDP), catch swapped pairs, and produce handover reports.

This template deploys a Next.js web service plus PostgreSQL. On first visit, create the administrator account at /sign-in. Then create a workspace and project, import a CSV plan, mark cables installed, paste neighbor evidence, and take a handover snapshot. Set BETTER_AUTH_URL and NEXT_PUBLIC_APP_URL to your public HTTPS domain after deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RackPatch | [byterouteops/RackPatch](https://github.com/byterouteops/RackPatch) (branch: master) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NODE_ENV` | RackPatch | production | Runtime mode; must be production |
| `DATABASE_URL` | RackPatch | - | Postgres connection string from the Postgres service |
| `BETTER_AUTH_URL` | RackPatch | - | Public HTTPS URL used for auth callbacks |
| `BETTER_AUTH_SECRET` | RackPatch | (secret) | Random secret for signing sessions |
| `NEXT_PUBLIC_APP_URL` | RackPatch | - | Public app URL for client-side links |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/api/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** TypeScript, PLpgSQL, CSS, PowerShell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/rackpatch)
