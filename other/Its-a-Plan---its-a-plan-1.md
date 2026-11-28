# Deploy It's a Plan on Railway

Project tracking with boards, cycles, docs, and AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/its-a-plan-1)

## About

It's a Plan is an open-source, self-hosted project management and issue tracking application for teams and AI agents. It provides configurable boards, cycles, initiatives, documents, dashboards, REST and MCP APIs, webhooks, and notifications. This template includes the browser interface, backend, background services, persistent PostgreSQL, and attachment storage on Railway.

This Docker-only template runs the upstream application images at version `1.7.0`. A Caddy gateway serves the web interface and API from one HTTPS hostname. PostgreSQL stores application data, and a Railway S3-compatible bucket stores attachments. The API applies database migrations through its original image command.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| bot | `ghcr.io/croffasia/itsaplan-bot:1.7.0` | Worker |
| worker | `ghcr.io/croffasia/itsaplan-worker:1.7.0` | Worker |
| web | `ghcr.io/croffasia/itsaplan-web:1.7.0` | Web service |
| gateway | `caddy:2.10.2` | Web service |
| api | `ghcr.io/croffasia/itsaplan-api:1.7.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `NODE_ENV` | bot | production |
| `NODE_ENV` | worker | production |
| `TELEMETRY_DISABLED` | worker | 1 |
| `S3_SECRET_ACCESS_KEY` | worker | (secret) |
| `PORT` | web | 3001 |
| `HOSTNAME` | web | 0.0.0.0 |
| `NODE_ENV` | web | production |
| `PORT` | gateway | 8080 |
| `CADDY_CONFIG` | gateway | {
	admin off
	auto_https off
}
:{$PORT} {
	handle_path /api/* {
		reverse_proxy {$API_UPSTREAM} {
			header_up X-Forwarded-Proto https
		}
	}
	handle {
		reverse_proxy {$WEB_UPSTREAM} {
			header_up X-Forwarded-Proto https
		}
	}
}
 |
| `PORT` | api | 3000 |
| `API_PORT` | api | 3000 |
| `NODE_ENV` | api | production |
| `BACKUP_DIR` | api | /backups |
| `CLIENT_IP_HEADER` | api | x-real-ip |
| `BETTER_AUTH_SECRET` | api | (secret) |
| `S3_FORCE_PATH_STYLE` | api | false |
| `S3_SECRET_ACCESS_KEY` | api | (secret) |
| `BACKUP_RETENTION_DAYS` | api | 30 |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'printf "%s" "$CADDY_CONFIG" | exec caddy run --config - --adapter caddyfile'`
- **Healthcheck:** `/`
- **Volume:** `/backups`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/its-a-plan-1)
