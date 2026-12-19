# Deploy Business Phone Inbox on Railway

Self-hosted team inbox for calls, SMS, MMS and voicemail via Twilio.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/business-phone-inbox)

## About

Business Phone Inbox is free, open-source team phone software for business calls, SMS, MMS, and voicemail, published by **WCAP Works Inc.** under the Apache License, Version 2.0.

This template provisions the `app` web service (Next.js with self-managed Better Auth, passkeys, and TOTP MFA), a private `postgres` database, and the `worker` background service for scheduled messages. After deploy, open your generated `https://` address at `/setup`, create your administrator account, and claim the installation once using `OBP_INSTALL_TOKEN` from the `app` service variables. Connect your own **Twilio** account in **Settings → Phone connection**.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | [WCAPWorks/business-phone-inbox](https://github.com/WCAPWorks/business-phone-inbox) | Web service |
| worker | [WCAPWorks/business-phone-inbox](https://github.com/WCAPWorks/business-phone-inbox) | Worker |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `NODE_ENV` | app | production |
| `OBP_DB_DRIVER` | app | pg |
| `VAPID_SUBJECT` | app | mailto:you@yourbusiness.com |
| `OBP_CRON_SECRET` | app | (secret) |
| `OBP_ENVIRONMENT` | app | production |
| `OBP_INSTALL_TOKEN` | app | (secret) |
| `BETTER_AUTH_SECRET` | app | (secret) |
| `ALLOW_LIVE_SMS_CAMPAIGNS` | app | false |
| `TWILIO_LIVE_SEND_ENABLED` | app | false |
| `NEXT_PUBLIC_AUTH_PROVIDER` | app | better-auth |
| `NODE_ENV` | worker | production |
| `OBP_DB_DRIVER` | worker | pg |
| `OBP_ENVIRONMENT` | worker | production |
| `BETTER_AUTH_SECRET` | worker | (secret) |
| `TWILIO_LIVE_SEND_ENABLED` | worker | false |
| `POSTGRES_DB` | postgres | railway |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Start command:** `npm run start`
- **Healthcheck:** `/api/install/status`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `npm run worker`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** TypeScript, HTML, JavaScript, Python, CSS, PLpgSQL, Dockerfile

[View on Railway →](https://railway.com/deploy/business-phone-inbox)
