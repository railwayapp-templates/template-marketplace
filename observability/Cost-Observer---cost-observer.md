# Deploy Cost Observer on Railway

Railway usage history, project budgets and alerts. REST API + MCP.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cost-observer)

## About

Self-hosted Railway usage history, project budgets and alerts for small teams and independent developers. Keep your monitoring data in your own Railway account, with a dashboard, REST API and read-only MCP integration.

This template provisions one Docker service and a persistent `/data` volume. It generates independent admin, encryption and viewer secrets, configures the public HTTPS origin and uses port 3000. Keep one replica because the database is SQLite.

1. Deploy the template in your own Railway workspace.
2. Open the generated service URL. Copy your generated `ADMIN_TOKEN` from that service's Variables tab and use it to sign in. Keep this token private.
3. In Connections, add your own Railway account/workspace token and workspace UUID, then choose Sync usage. The connection token is encrypted at rest.
4. Set project budgets. Configure optional notification destinations using the linked documentation. Polling runs every 15 minutes; history is retained for 90 days by default.

Use `/api/ready` for readiness checks and `/openapi.json` for the API specification. Do not rotate `ENCRYPTION_KEY` without a migration plan: it protects stored connection credentials. Back up your volume before upgrades.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| railway-cost-observer | [ttyf2tbds5-debug/railway-cost-observer](https://github.com/ttyf2tbds5-debug/railway-cost-observer) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Internal web port. Keep 3000 to match the template HTTP proxy. |
| `APP_URL` | - | Exact HTTPS browser origin. Automatically uses the generated Railway domain; update if adding a custom domain. |
| `ADMIN_TOKEN` | (secret) | Generated private admin login token. After deployment, copy its resolved value from Variables to sign in. |
| `DATABASE_URL` | file:/data/cost-observer/data.db | SQLite database on the persistent /data volume. Keep this default and use one replica. |
| `VIEWER_TOKEN` | (secret) | Generated token for read-only API/MCP access. Keep private and separate from the admin token. |
| `ENCRYPTION_KEY` | - | Generated encryption key for stored Railway credentials. Keep private; do not change it without migrating encrypted data. |
| `NEXT_TELEMETRY_DISABLED` | 1 | Keep 1 to disable Next.js anonymous framework telemetry. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability · **Languages:** TypeScript, JavaScript, Shell, Dockerfile, PowerShell

[View on Railway →](https://railway.com/deploy/cost-observer)
