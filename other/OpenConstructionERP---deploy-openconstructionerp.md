# Deploy OpenConstructionERP on Railway

Open-source construction ERP: BOQ, takeoff, 4D schedule, 5D cost

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-openconstructionerp)

## About

This template deploys OpenConstructionERP, an open-source construction ERP covering bills of quantities, takeoff, 4D scheduling and 5D cost, as an independent community packaging on Railway.

OpenConstructionERP is AGPL-3.0 construction ERP software for bills of quantities, takeoff, 4D schedules and 5D cost models.

This is independent community packaging of datadrivenconstruction/OpenConstructionERP 19.7.0. It is not affiliated with or endorsed by OpenConstructionERP, DataDrivenConstruction, or Artem Boiko.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openconstructionerp | `ghcr.io/onepush-dev/openconstructionerp:19.7.0` | Web service |
| postgres | `postgres:16-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `JWT_SECRET` | openconstructionerp | (secret) | Generated key that signs login tokens |
| `OE_DB_HOST` | openconstructionerp | - | Private hostname of the bundled Postgres service |
| `OE_DB_PASSWORD` | openconstructionerp | (secret) | Postgres password, referenced from the postgres service |
| `ALLOWED_ORIGINS` | openconstructionerp | - | Allowed CORS origin; the public domain, add custom domains here |
| `OE_OWNER_PASSWORD` | openconstructionerp | (secret) | Generated password for the owner admin account owner@example.com |
| `DEMO_USER_PASSWORD` | openconstructionerp | (secret) | Generated password for the demo admin demo@openconstructionerp.com |
| `DEMO_MANAGER_PASSWORD` | openconstructionerp | (secret) | Generated password for the demo manager account |
| `DEMO_ESTIMATOR_PASSWORD` | openconstructionerp | (secret) | Generated password for the demo estimator account |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated Postgres superuser password |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-openconstructionerp)
