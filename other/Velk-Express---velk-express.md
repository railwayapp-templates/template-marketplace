# Deploy Velk Express on Railway

Client portal for web designers, devs and agencies: tickets, quotes

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/velk-express)

## About

Velk Express is an open-source client portal and help desk for people who build and look after websites: web designers, developers, studios and agencies. Clients open tickets, follow replies and approve quotes in their own area; you and your team answer, log hours and send charges. One install serves one business, under your name and logo.

This template runs the official Velk Express Docker image with a PostgreSQL database and a Railway Bucket for uploaded files, already connected through variable references, so there is nothing to type. On the first start the app applies its database migrations. When the deploy is ready, open the generated domain and finish the install screen (business name, your name, e-mail and password). Then turn on backups for the Postgres service: the app does not back up the database itself. To update, redeploy the Velk Express service; it pulls the newest 0.x image and applies any new migrations.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Velk Express | `ghcr.io/elleven-digital/velk-express:0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Velk Express | 3000 | Port the app listens on. Keep 3000. |
| `APP_URL` | Velk Express | - | Public address of the app. Uses the Railway domain by default; change it if you add your own domain. |
| `S3_BUCKET` | Velk Express | - | Bucket for uploaded files. Points to the velk-files bucket. |
| `S3_REGION` | Velk Express | - | Region of the velk-files bucket. |
| `S3_ENDPOINT` | Velk Express | - | S3 endpoint of the velk-files bucket. |
| `DATABASE_URL` | Velk Express | - | Connection to the Postgres service in this template. |
| `S3_ACCESS_KEY_ID` | Velk Express | - | Access key of the velk-files bucket. |
| `S3_SECRET_ACCESS_KEY` | Velk Express | (secret) | Secret key of the velk-files bucket. |
| `POSTGRES_DB` | Postgres | railway | Default database created when the image starts. |
| `DATABASE_URL` | Postgres | - | URL to connect to the Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to the Postgres database. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to the Postgres database. Generated for you. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/velk-express)
