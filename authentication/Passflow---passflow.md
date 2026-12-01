# Deploy Passflow on Railway

Self-hosted auth server with passkeys, OIDC and an admin panel

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/passflow)

## About

Passflow is a source-available auth server with an admin panel. It is an OIDC and OAuth2 provider with passkeys, magic links, social login, 2FA and multi-tenancy. This template runs its Docker image with a Postgres database and a bucket.

The template has three parts: Passflow, Postgres and a bucket. Passflow keeps users and sessions in Postgres, and its settings and keys in the bucket. Anyone with a copy of the bucket has those keys. For production, keep settings and keys in a separate store such as AWS SSM. When you deploy, you type the first admin sign-in as email:password. Open `/adminpanel` on the public domain, sign in and add a passkey. Then delete `PASSFLOW_EMERGENCY_LOGIN_CREDENTIALS` and redeploy. The image is pinned to one release, so you choose when to update.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Passflow | `passflow/passflow:v0.100.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Passflow | 8765 | Port Passflow listens on. Keep it the same as the public domain's target port. |
| `AWS_REGION` | Passflow | auto | Region name for the bucket's S3 endpoint. Railway buckets use auto. |
| `BUCKET_NAME` | Passflow | - | Name of the bucket that holds Passflow's settings and keys. |
| `DATABASE_URL` | Passflow | - | Postgres connection URL. Passflow keeps users and sessions there. |
| `CLIENT_IP_HEADER` | Passflow | X-Real-IP | Header Railway writes the user's address into. Passflow records that address. |
| `AWS_ACCESS_KEY_ID` | Passflow | - | Access key ID for the bucket. |
| `AWS_ENDPOINT_URL_S3` | Passflow | - | S3 endpoint of the bucket. |
| `AWS_SECRET_ACCESS_KEY` | Passflow | (secret) | Secret access key for the bucket. |
| `PASSFLOW_EMERGENCY_LOGIN_CREDENTIALS` | Passflow | (secret) | Your first admin sign-in, typed as email:password. No comma in the password. Remove it after you add a passkey. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/passflow)
