# Deploy G-Spot Assistant: Gmail, Calendar, Drive for Claude on Railway

Your own Gmail, Calendar, Drive and Sheets connector for Claude.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/g-spot-assistant-gmail-calendar-drive-fo)

## About

G-Spot Assistant is your own private connector between Claude and your Google accounts: Gmail, Calendar, Drive and Sheets, for one or several accounts (yours, a work account, a relative's with their agreement). Claude can then sort your inbox, draft and send mail, plan your agenda, find and save documents, always asking before it sends anything.

It is one small service. You type your Google email address on the deploy form; the encryption key is generated for you. A volume keeps your Google sign-ins, encrypted. Nobody else can sign in: the server is yours alone.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| assistant | `ghcr.io/romaxnova/g-spot-assistant:stable` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Leave as it is. |
| `OWNER_EMAILS` | - | Your Google email address: the only one allowed to sign in to this server. Several: separate them with commas. |
| `DEFAULT_TIMEZONE` | Europe/Paris | Your time zone, e.g. Europe/Paris or America/New_York. |
| `GOOGLE_CLIENT_ID` | - | Got a shared Google key from a friend? Paste its client ID here. Otherwise leave empty: your server's page shows how to make your own. |
| `GOOGLE_CLIENT_SECRET` | (secret) | Got a shared Google key from a friend? Paste its client secret here. Otherwise leave empty. |
| `TOKEN_ENCRYPTION_KEY` | (secret) | Generated for you. Keeps your Google sign-ins encrypted. Never change it. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/g-spot-assistant-gmail-calendar-drive-fo)
