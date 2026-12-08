# Deploy SignuDoc (Official Release) on Railway

DocuSign alternative: send PDFs for e-signature, with reminders and audit

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/signudoc-official-release)

## About

SignuDoc is an open source e-signature platform and DocuSign alternative. Upload a PDF, name up to 25 signers who sign in order or at the same time, place signature, date, text and choice fields, and send. Signers sign in the browser without an account. Every finished PDF is sealed against tampering and comes with a certificate of completion and a hash-chained audit trail.

This template runs SignuDoc v0.9.7 as two services:

- **SignuDoc**: the web app and API. It is built from the tagged release with the app code unchanged. PDFs, sealed copies and certificates are kept on this service's volume.
- **Postgres**: the database, with its own volume.

SignuDoc is written for Vercel, where the platform runs database migrations at build time and calls the app's daily cron routes. This template does both for you. Migrations run on every boot. The app also calls its own cleanup, reminder and webhook retry routes once a day. You fill in one thing, your Resend API key. Every secret is generated.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SignuDoc | `ghcr.io/hmseeb/signudoc-railway:0.9.7` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | SignuDoc | 3000 | Port the app listens on. The public domain targets it. |
| `APP_URL` | SignuDoc | - | Public address, used in signing links and emails. With a custom domain, set it to https://YOUR_DOMAIN. |
| `CRON_SECRET` | SignuDoc | (secret) | Bearer token for the daily cleanup, reminders and webhook retries, which the app calls on itself. |
| `SETUP_TOKEN` | SignuDoc | (secret) | Asked for on the first-run /setup page, so only you can claim the new install. Copy it from here. |
| `DATABASE_URL` | SignuDoc | - | Postgres on the private network. Migrations run on every boot. |
| `RESEND_API_KEY` | SignuDoc | (secret) | Your Resend API key (free plan at resend.com). SignuDoc emails signing links and finished documents through it. Documents cannot be sent without it. |
| `STORAGE_DRIVER` | SignuDoc | local | PDFs are kept on this service's volume. |
| `STRICT_SECRETS` | SignuDoc | (secret) | Refuse to start without the secrets above, and keep the internal routes closed without CRON_SECRET. |
| `CLIENT_IP_HEADER` | SignuDoc | x-real-ip | Header Railway's edge writes the visitor's real address to. Used for rate limits and the signing audit trail. |
| `STORAGE_LOCAL_DIR` | SignuDoc | /data/storage | Folder on the volume where PDFs are kept. |
| `BETTER_AUTH_SECRET` | SignuDoc | (secret) | Signs sessions and encrypts the seal key and two-step sign-in secrets. Never change it after the first boot. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/verify`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/signudoc-official-release)
