# Deploy Budgero on Railway

Zero-based budgeting app with end-to-end encryption and offline use

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/budgero)

## About

Budgero is a zero-based budgeting app: you give every dollar a job before you spend it. Budgets are encrypted in your browser before they reach the server, so the server stores data it can't read. It works offline, supports multiple currencies, and imports from YNAB and CSV.

Budgero is a single Go binary with the web app built in, and it stores everything in SQLite on one volume. This template runs the official `budgero/budgero` image with a volume at `/data`, a public HTTPS domain, and a health check.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| budgero/budgero:v1.21.5 | `budgero/budgero:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3001 | Port Budgero listens on. Railway’s domain and health check use it too. |
| `SELF_HOST_JWT_SECRET` | (secret) | Signing key for logins, generated once at deploy. Keeps you logged in across redeploys. |
| `WEBSOCKET_ALLOWED_ORIGINS` | - | Web addresses allowed to sync. If you add a custom domain, append it comma-separated (e.g. ,https://budget.example.com), or the app can’t load your budget. |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/budgero)
