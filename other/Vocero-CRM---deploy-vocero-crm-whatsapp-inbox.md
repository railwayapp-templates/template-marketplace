# Deploy Vocero CRM on Railway

WhatsApp CRM with shared inbox, contacts and sales pipeline

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-vocero-crm-whatsapp-inbox)

## About

This template deploys Vocero CRM, an open-source CRM for businesses selling through WhatsApp Cloud API, with a shared inbox, contacts, and a sales pipeline.

Vocero CRM is an open-source WhatsApp CRM. This template runs it on Railway in your own project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| vocero | `ghcr.io/onepush-dev/vocero-crm:2.7.0-r3` | Web service |
| Postgres | `postgres:16-alpine@sha256:aa6cb33cf4c19c765cefcf48d96176258800870a9a1e930ad126200f9d825139` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `APP_BASE_URL` | vocero | - | Public HTTPS URL of the CRM (Railway domain); used for login and to build the WhatsApp webhook URL |
| `DATABASE_URL` | vocero | - | PostgreSQL connection string, wired to the Postgres service's generated password and private domain |
| `ENCRYPTION_KEY` | vocero | - | Key that encrypts WhatsApp and AI tokens at rest; 43 base64 chars = 32 bytes (generated). Never change it after connecting channels |
| `BETTER_AUTH_SECRET` | vocero | (secret) | Secret that signs login sessions (generated, 48 chars) |
| `VOCERO_ADMIN_PASSWORD` | vocero | (secret) | Password for the owner account admin@example.com, created before the public URL opens (generated, 24 chars) |
| `META_WEBHOOK_VERIFY_TOKEN` | vocero | (secret) | WhatsApp webhook verify token and secret path segment of /api/webhooks/wa/<token> (generated, 64 hex) |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password of the postgres superuser (generated, 32 chars) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-vocero-crm-whatsapp-inbox)
