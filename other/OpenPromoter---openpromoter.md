# Deploy OpenPromoter on Railway

Open-source affiliate and referral software for SaaS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openpromoter)

## About

OpenPromoter is open-source affiliate and referral program software for SaaS companies. It tracks referrals from Stripe, Paddle, Lemon Squeezy, Polar and Chargebee, checks every sale for fraud and prepares partner payouts. It takes 0% of your payouts.

This template runs the official OpenPromoter container image with a Postgres 16 database. Railway generates the secrets and the public domain for you. The app sets up its database tables when it starts. After it is live, open your domain, create your account and add your billing provider keys in Settings. Email is optional. Without an SMTP address the app logs the emails it would send. Set SMTP_URL or RESEND_API_KEY to send them.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16` | Database |
| OpenPromoter | `ghcr.io/openpromoter/openpromoter:0.1.2` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | OpenPromoter | 3000 | The port the app listens on. Leave it as 3000. |
| `APP_URL` | OpenPromoter | - | The public address of your app. Railway fills it in from your domain. |
| `SEED_DEMO` | OpenPromoter | false | Set to true to load demo data. Leave it false for a real program. |
| `EMAIL_FROM` | OpenPromoter | OpenPromoter <hello@example.com> | The sender on emails. Change example.com to your own domain. |
| `DATABASE_URL` | OpenPromoter | - | The connection string for the Postgres database in this template. |
| `ENCRYPTION_KEY` | OpenPromoter | - | Encrypts stored keys such as billing provider credentials. Railway generates it. Never change it after you deploy. |
| `BETTER_AUTH_SECRET` | OpenPromoter | (secret) | Signs user sessions. Railway generates it for you. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/openpromoter)
