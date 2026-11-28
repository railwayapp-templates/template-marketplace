# Deploy NutriTrace on Railway

Private nutrition and macro tracker PWA with barcode scanning

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-nutritrace-nutrition-tracker)

## About

This template deploys NutriTrace, a self-hosted nutrition and macro tracker PWA, as independent community packaging of TraceApps/nutritrace v1.4.0 (AGPL-3.0). It is not affiliated with or endorsed by NutriTrace or TraceApps.

Hosting NutriTrace on Railway means your food log, weight history, goals and uploaded photos sit in a SQLite database and uploads folder on a volume you control, not on a vendor's cloud.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nutritrace | `ghcr.io/onepush-dev/nutritrace:1.4.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `JWT_SECRET` | (secret) | Generated secret that signs login sessions; also derives the at-rest key for OIDC and wearable tokens, so keep it stable |
| `RECOVERY_TOKEN` | (secret) | Generated lockout-recovery token; enter it on the login page if you ever lock yourself out |
| `NUTRITRACE_ADMIN_PASSWORD` | (secret) | Generated password for the admin account created on first boot (sign in as admin); change it in the app afterwards |

## Configuration

- **Healthcheck:** `/api/auth/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-nutritrace-nutrition-tracker)
