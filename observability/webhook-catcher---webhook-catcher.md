# Deploy webhook-catcher on Railway

🔍 Developer-friendly webhook debugging tool with real-time capture

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/webhook-catcher)

## About

Webhook Catcher gives you a public URL where you can receive webhooks and see exactly what your service is sending.

I built it to make debugging webhooks easier. You can inspect incoming requests, search through previous events, and replay them without having to trigger the original event again.

Everything runs in a single service with SQLite for storage.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| webhook-catcher | [BigDaddyAman/webhook-catcher](https://github.com/BigDaddyAman/webhook-catcher) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `ADMIN_TOKEN` | (secret) | Admin token required to replay webhooks and clear logs. Leave empty to disable both operations. |
| `REPLAY_URLS` | - | Optional: Comma-separated list of allowed HTTPS replay destinations. Leave empty to disable replay. |
| `MAX_BODY_BYTES` | 1048576 | Maximum webhook payload size in bytes. Default is 1 MiB. |
| `FRONTEND_PASSWORD` | (secret) | Password to access the dashboard and webhook logs. Use any username when signing in. Leave empty to make the dashboard public. |
| `LOG_RETENTION_DAYS` | 0 | Automatically delete logs older than the specified number of days. Set to 0 to keep all logs. |
| `FORWARD_WEBHOOK_URL` | - | Optional: Automatically forward incoming webhooks to another service. |
| `REQUESTS_PER_MINUTE` | 120 | Maximum requests per minute per client IP per worker. |
| `FORWARD_WEBHOOK_TOKEN` | (secret) | Optional: Bearer token used to authenticate forwarded webhooks. |
| `LOG_CLEANUP_INTERVAL_SECONDS` | 3600 | How often to check for expired logs. Default is 3600 seconds (1 hour). |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Observability · **Languages:** HTML, Python, CSS, Dockerfile

[View on Railway →](https://railway.com/deploy/webhook-catcher)
