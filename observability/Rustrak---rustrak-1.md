# Deploy Rustrak on Railway

Self-hosted error tracker compatible with Sentry SDKs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rustrak-1)

## About

[Rustrak](https://github.com/rustrak/rustrak) is a lightweight self-hosted error tracker that accepts events from any Sentry SDK, with logs, transactions, release health and a built-in dashboard in a single process.

This template runs the official `rustrak/rustrak-server:latest` image (SQLite backend) with a persistent volume at `/data`. The first admin is created on startup: sign in with email `admin@example.com` and the password shown in the `CREATE_SUPERUSER` variable on the service Variables tab (the part after the colon), then change it. `PUBLIC_URL` is set to your Railway domain so project DSNs are reachable. Anonymous telemetry is turned off.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Rustrak | `rustrak/rustrak-server:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SESSION_SECRET_KEY` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/rustrak-1)
