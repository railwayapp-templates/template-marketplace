# Deploy Otari.AI on Railway

OpenAI-compatible LLM gateway: virtual keys, budgets, usage tracking

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/otariai)

## About

A

B

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| mzdotai/otari:latest | `mzdotai/otari:0.27.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | mzdotai/otari:latest | 8000 | OTARI_MASTER_KEY |
| `OTARI_MASTER_KEY` | mzdotai/otari:latest | - | OTARI_SECRET_KEY |
| `OTARI_SECRET_KEY` | mzdotai/otari:latest | (secret) | OTARI_PROVIDER_ACCOUNT_PEPPER |
| `AWS_ACCESS_KEY_ID` | mzdotai/otari:latest | - | AWS_SECRET_ACCESS_KEY |
| `OTARI_DATABASE_URL` | mzdotai/otari:latest | - | OTARI_FILES_BACKEND |
| `OTARI_FILES_BACKEND` | mzdotai/otari:latest | s3 | OTARI_FILES_S3_BUCKET |
| `AWS_SECRET_ACCESS_KEY` | mzdotai/otari:latest | (secret) | OTARI_FILES_RETENTION_HOURS |
| `OTARI_DEFAULT_PRICING` | mzdotai/otari:latest | true | OTARI_REQUIRE_PRICING |
| `OTARI_FILES_S3_BUCKET` | mzdotai/otari:latest | - | OTARI_FILES_S3_REGION |
| `OTARI_FILES_S3_REGION` | mzdotai/otari:latest | - | OTARI_FILES_S3_ENDPOINT_URL |
| `OTARI_PUBLIC_BASE_URL` | mzdotai/otari:latest | - | This deployment's public URL, with no trailing slash. Builds OAuth redirect URIs, the passkey relying-party ID and the links in outgoing email. Pre-wired to the service's Railway domain; change it if you attach a custom domain. |
| `OTARI_REQUIRE_PRICING` | mzdotai/otari:latest | false | OTARI_FORWARDED_ALLOW_IPS |
| `OTARI_FORWARDED_ALLOW_IPS` | mzdotai/otari:latest | * | OTARI_PUBLIC_BASE_URL (optional) |
| `OTARI_FILES_RETENTION_HOURS` | mzdotai/otari:latest | 168 | OTARI_DEFAULT_PRICING |
| `OTARI_FILES_S3_ENDPOINT_URL` | mzdotai/otari:latest | - | AWS_ACCESS_KEY_ID |
| `OTARI_PROVIDER_ACCOUNT_PEPPER` | mzdotai/otari:latest | - | OTARI_DATABASE_URL |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v1/health/readiness`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/otariai)
