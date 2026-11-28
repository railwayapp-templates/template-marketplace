# Deploy It's a Plan on Railway

Self-hosted project tracker with boards, cycles and AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/its-a-plan)

## About

It's a Plan is a project tracker you host yourself, an open-source alternative to Linear and Jira. Plan work on boards and in cycles, and add AI agents that pick up tasks alongside your team.

One click sets up everything: the app, a database, file storage for attachments, and a proxy that gives you a single link to open. Passwords and keys are generated for you, and updates install automatically.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| bot | `ghcr.io/croffasia/itsaplan-pro-bot:latest` | Worker |
| worker | `ghcr.io/croffasia/itsaplan-pro-worker:latest` | Worker |
| proxy | `caddy:2-alpine` | Web service |
| web | `ghcr.io/croffasia/itsaplan-pro-web:latest` | Worker |
| api | `ghcr.io/croffasia/itsaplan-pro-api:latest` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | postgres | railway | Name of the database created on first boot. |
| `DATABASE_URL` | postgres | - | Connection string used by the api and the worker. |
| `POSTGRES_USER` | postgres | (secret) | Superuser created on first boot. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Superuser password, generated per deploy. |
| `NODE_ENV` | bot | production | Runtime mode. Keep it on production. |
| `DATABASE_URL` | bot | - | Database URL |
| `SERVICE_URL_API` | bot | - | Private address of the API inside the project. |
| `APP_ENCRYPTION_KEY` | bot | - | Encryption Key |
| `WORKER_INTERNAL_TOKEN` | bot | (secret) | Shared secret for the API internal routes. |
| `NODE_ENV` | worker | production | Runtime mode. Keep it on production. |
| `DATABASE_URL` | worker | - | Postgres connection string. |
| `SERVICE_URL_API` | worker | - | Private address of the API inside the project. |
| `APP_ENCRYPTION_KEY` | worker | - | Encryption Key |
| `WORKER_INTERNAL_TOKEN` | worker | (secret) | Shared secret for the API internal routes. |
| `PORT` | proxy | 8080 | Port Caddy listens on and Railway routes public traffic to. |
| `CADDYFILE` | proxy | {
	auto_https off
	admin off
	servers {
		trusted_proxies static 0.0.0.0/0 ::/0
	}
}

:{$PORT} {
	handle /healthz {
		respond "ok" 200
	}
	handle_path /api/* {
		reverse_proxy api.railway.internal:3000
	}
	@oauth path /.well-known/oauth-authorization-server* /.well-known/oauth-protected-resource* /.well-known/openid-configuration*
	handle @oauth {
		reverse_proxy api.railway.internal:3000
	}
	handle {
		reverse_proxy web.railway.internal:3001
	}
}
 | Caddy config. One public domain: /api/* goes to the api with the prefix removed, OAuth discovery to the api, everything else to web. |
| `PORT` | web | 3001 | Port the web server listens on. |
| `API_URL` | web | - | Public origin of the api. Set automatically to the proxy domain with /api. With your own domain on proxy: https://your-domain/api |
| `APP_URL` | web | - | Public origin of the web app. Set automatically to the proxy domain. With your own domain on proxy: https://your-domain |
| `HOSTNAME` | web | :: | Interface the web server binds to. :: listens on IPv6 and IPv4, so the proxy reaches web over the private network. |
| `NODE_ENV` | web | production | Runtime mode. Keep it on production. |
| `PORT` | api | 3000 | Port Railway routes traffic to. |
| `API_URL` | api | - | Public origin of the API. Taken from the web service. |
| `APP_URL` | api | - | Public origin of the web app. Taken from the web service. |
| `API_PORT` | api | 3000 | Port the API process listens on. |
| `NODE_ENV` | api | production | Runtime mode. Keep it on production. |
| `S3_BUCKET` | api | - | Bucket that holds uploaded files. |
| `S3_REGION` | api | - | Region reported to the S3 client. |
| `S3_ENDPOINT` | api | - | Object storage endpoint for attachments. |
| `DATABASE_URL` | api | - | Postgres connection string. |
| `S3_ACCESS_KEY_ID` | api | - | Access key for the bucket. |
| `APP_ENCRYPTION_KEY` | api | - | Encrypts stored AI provider keys. Changing it makes existing ones unreadable. |
| `BETTER_AUTH_SECRET` | api | (secret) | Signs session cookies. Generated per deploy. |
| `S3_FORCE_PATH_STYLE` | api | false | Keep false for Railway buckets. Set true for MinIO. |
| `S3_SECRET_ACCESS_KEY` | api | (secret) | Secret key for the bucket. |
| `WORKER_INTERNAL_TOKEN` | api | (secret) | Shared secret the worker and the bot authenticate with. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'printf "%s" "$CADDYFILE" > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/login`
- **Healthcheck:** `/`

**Category:** Other · **Verified:** Yes

[View on Railway →](https://railway.com/deploy/its-a-plan)
