# Deploy Passflow with your own Postgres on Railway

Self-hosted auth server for your own Neon or Supabase Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/passflow-with-your-own-postgres)

## About

Passflow is a source-available auth server with an admin panel. It is an OIDC and OAuth2 provider with passkeys, magic links, social login, 2FA and multi-tenancy. This template runs its Docker image with a Postgres database you already have at Neon or Supabase.

You paste a Neon or Supabase URL as `DATABASE_URL`. It must have `sslmode=require` or `verify-full`. Passflow keeps users and sessions in Postgres, and its settings and keys in the bucket. Anyone with a copy of the bucket has those keys. For production, keep settings and keys in a separate store such as AWS SSM. When you deploy, you type the first admin sign-in as email:password. Open `/adminpanel` on the public domain, sign in and add a passkey. Then delete `PASSFLOW_EMERGENCY_LOGIN_CREDENTIALS` and redeploy. The image is pinned to one release, so you choose when to update.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Passflow | `passflow/passflow:v0.100.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8765 | Port Passflow listens on. Keep it the same as the public domain's target port. |
| `AWS_REGION` | auto | Region name for the bucket's S3 endpoint. Railway buckets use auto. |
| `BUCKET_NAME` | - | Name of the bucket that holds Passflow's settings and keys. |
| `DATABASE_URL` | - | Your Neon pooled URL, or your Supabase session pooler URL (port 5432). It must have ?sslmode=require (or verify-full). |
| `CLIENT_IP_HEADER` | X-Real-IP | Header Railway writes the user's address into. Passflow records that address. |
| `AWS_ACCESS_KEY_ID` | - | Access key ID for the bucket. |
| `AWS_ENDPOINT_URL_S3` | - | S3 endpoint of the bucket. |
| `AWS_SECRET_ACCESS_KEY` | (secret) | Secret access key for the bucket. |
| `PASSFLOW_EMERGENCY_LOGIN_CREDENTIALS` | (secret) | Your first admin sign-in, typed as email:password. No comma in the password. Remove it after you add a passkey. |

## Configuration

- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/passflow-with-your-own-postgres)
