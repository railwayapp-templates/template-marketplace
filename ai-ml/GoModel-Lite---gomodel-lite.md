# Deploy GoModel Lite on Railway

Single-service AI gateway with persistent SQLite storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gomodel-lite)

## About

GoModel is an open-source AI gateway with OpenAI-compatible and Anthropic-compatible APIs, streaming, routing, managed application keys, usage tracking, and a built-in dashboard. GoModel Lite packages the gateway as a single Railway service with persistent SQLite storage.

Choose GoModel Lite when you want the smallest deployment and do not need a separate database or shared Redis cache. It runs the same GoModel software as the larger [GoModel template](https://railway.com/deploy/gomodel), but is intended for one application instance.

Railway creates an HTTPS endpoint, generates the administrator key, and mounts a volume at `/app/data`. SQLite stores configuration, managed keys, usage, and request-log metadata. No model provider or inference credits are included; add your own provider after deployment.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GoModel | `enterpilot/gomodel:0.2.13` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | HTTP listener port. Must match the public domain target port; Railway handles HTTPS. |
| `SQLITE_PATH` | /app/data/gomodel.db | SQLite database for usage, audit metadata, managed keys, and admin state. Keep this path inside the attached volume. |
| `ADMIN_UI_ENABLED` | true | Change to false and redeploy to hide only the dashboard while retaining the authenticated admin API. Requires ADMIN_ENDPOINTS_ENABLED=true. |
| `GOMODEL_MASTER_KEY` | - | Generated administrator key. Retrieve from this service’s Railway Variables tab to sign in to /admin/dashboard. Keep private; use separate application keys. |
| `LOGGING_LOG_BODIES` | false | Do not persist full prompts/responses in audit logs. Usage and metadata remain enabled. This does not disable response caching. |
| `ADMIN_ENDPOINTS_ENABLED` | true | Change to false and redeploy to disable both the admin API and dashboard, regardless of ADMIN_UI_ENABLED. The model API remains available. |

## Configuration

- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/gomodel-lite)
