# Deploy Chuno on Railway

Photo selection for wedding photographers: families swipe to pick photos

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chuno)

## About

Chuno is a self-hosted, open source photo selection tool for wedding photographers. You upload a wedding, send the family one WhatsApp link, and everyone swipes on their own phone to pick album photos. You get back one shared list of picks.

Chuno is one Go binary in a small Docker image, with Postgres for data. This template runs both. Photos never pass through the server: browsers upload straight to your S3-compatible bucket (Cloudflare R2, AWS S3, Backblaze B2, MinIO…) and phones load them straight from it with signed links. Railway only runs the app and the database, so a whole studio fits comfortably on the Hobby plan.

After deploying, open the Chuno service's public address. The setup code for the owner account is in the Chuno service's Deploy Logs. Connect your bucket in the app, or fill in the four optional S3 values when you deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Chuno | `ghcr.io/fateh999/chuno:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | Chuno | 8080 |
| `SECRET_KEY` | Chuno | (secret) |
| `TRUSTED_PROXY` | Chuno | true |
| `S3_SECRET_ACCESS_KEY` | Chuno | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/chuno)
