# Deploy PocketOne on Railway

Open-source PocketBase fork: auth, realtime DB, JS hooks and live deploys

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pocketone)

## About

PocketOne is an open-source (MIT) fork of PocketBase: a complete backend in a single service, with a realtime database, user auth, file storage and an admin dashboard. It adds JavaScript and TypeScript hooks, server-rendered pages, point-in-time restore, one-command code deploys and an MCP endpoint for AI agents.

This template deploys PocketOne to Railway in one click. You get one service, built from the official PocketOne release, and a Railway volume at `/pb` for your data. Enter an email for your admin account and Railway does the rest. It generates the admin password and an encryption key for app settings, gives the service a public `*.up.railway.app` domain with HTTPS, and health-checks it before traffic switches over. Your database, uploaded files and deployed code all live on the volume, so redeploys and restarts don't lose anything. There's no separate database service to add or pay for.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| railway-pocketone | [ju-li/railway-pocketone](https://github.com/ju-li/railway-pocketone) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8090 | Port PocketOne listens on. |
| `APP_URL` | - | Public URL for email links, SES/SNS and MCP. Set your custom domain here if you add one. |
| `SMTP_TLS` | false | Optional. Set to true for port 465 (implicit TLS); keep false for 587. |
| `SMTP_HOST` | - | Optional. Your mail provider's SMTP host. Without SMTP, auth emails aren't sent. |
| `SMTP_PORT` | 587 | Optional. SMTP port, usually 587 (STARTTLS) or 465 (TLS). |
| `SMTP_PASSWORD` | (secret) | Optional. SMTP password or API key from your mail provider. |
| `SMTP_USERNAME` | (secret) | Optional. SMTP username from your mail provider. |
| `SENDER_ADDRESS` | - | Optional. From address on outgoing emails, e.g. hello@yourdomain.com. |
| `SUPERUSER_EMAIL` | - | Email for the PocketOne admin (superuser) account. You sign in at /_/ with it. |
| `PB_ENCRYPTION_KEY` | - | 32-character key that encrypts app settings. Don't change or remove it after first deploy. |
| `SUPERUSER_PASSWORD` | (secret) | Admin password, generated at deploy. Change it and redeploy to reset the admin password. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/pb`

**Category:** Starters · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/pocketone)
