# Deploy LastSignal on Railway

Self-hosted E2EE dead man's switch with email check-ins

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-lastsignal-dead-mans-switch)

## About

This template deploys LastSignal, a self-hosted end-to-end encrypted dead man's switch, as independent community packaging of giovantenne/lastsignal v1.1.1 (MIT). It is not affiliated with or endorsed by LastSignal.

This template runs the MIT-licensed LastSignal project as a single Railway service called lastsignal, built from ghcr.io/onepush-dev/lastsignal:1.1.1.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| lastsignal | `ghcr.io/onepush-dev/lastsignal:1.1.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `SMTP_HOST` | - | Your SMTP server hostname (e.g. smtp-relay.brevo.com, smtp.resend.com); required for sign-in links and check-ins |
| `SMTP_PASS` | - | Password or API key for your SMTP server |
| `SMTP_USER` | (secret) | Username for your SMTP server (often an API key name or your account email) |
| `SMTP_DOMAIN` | - | HELO domain announced to the SMTP server; defaults to the Railway domain |
| `APP_BASE_URL` | - | Public HTTPS address used in magic links and check-in emails; follows the Railway domain, change it if you add a custom domain |
| `SECRET_KEY_BASE` | (secret) | Generated Rails secret that signs sessions and magic-link tokens; keep it stable (changing it signs everyone out) |
| `SMTP_FROM_EMAIL` | - | Sender address for all LastSignal emails; must be verified with your SMTP provider |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/rails/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-lastsignal-dead-mans-switch)
