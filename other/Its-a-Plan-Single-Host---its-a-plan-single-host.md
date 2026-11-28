# Deploy It's a Plan (Single Host) on Railway

Linear and Plane alternative with AI agents, no custom domain needed

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/its-a-plan-single-host)

## About

It's a Plan is an open-source project tracker in the spirit of Linear and Plane: issues, boards, cycles, initiatives, docs and dashboards, with AI agents that pick up work, chat about it and report back. This template runs the whole stack on the free Railway domain the moment it deploys. No custom domain, no DNS and no variables to fill in.

It's a Plan ships as four images (api, web, worker, Telegram bot) plus Postgres and S3-compatible storage for attachments. The browser needs the web app and the API on one site so the login cookie works. Railway's `*.up.railway.app` domains are on the Public Suffix List, so a web and an API on two separate Railway subdomains cannot share a session, and sign-in bounces back to the login page.

This template solves that with a small Caddy proxy in front. It serves the web app at `/` and the API at `/api` on a single host, which is the "API on a path" mode the It's a Plan docs describe. The session cookie stays host-only (`__Host-` prefixed) and everything works on the generated domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| worker | `ghcr.io/croffasia/itsaplan-worker:latest` | Worker |
| proxy | `caddy:2` | Web service |
| api | `ghcr.io/croffasia/itsaplan-api:latest` | Worker |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| web | `ghcr.io/croffasia/itsaplan-web:latest` | Worker |
| bot | `ghcr.io/croffasia/itsaplan-bot:latest` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NODE_ENV` | worker | production | Runtime mode. Keep it on production. |
| `S3_BUCKET` | worker | - | Bucket for imported attachments. |
| `S3_REGION` | worker | - | Region reported to the S3 client. |
| `S3_ENDPOINT` | worker | - | Object storage endpoint. |
| `DATABASE_URL` | worker | - | Postgres connection string. |
| `SERVICE_URL_API` | worker | - | Private address of the API. |
| `S3_ACCESS_KEY_ID` | worker | - | Access key for the bucket. |
| `APP_ENCRYPTION_KEY` | worker | - | Same key the api uses. |
| `S3_FORCE_PATH_STYLE` | worker | false | Keep false for Railway buckets. |
| `S3_SECRET_ACCESS_KEY` | worker | (secret) | Secret key for the bucket. |
| `WORKER_INTERNAL_TOKEN` | worker | (secret) | Shared secret for the API internal routes. |
| `PORT` | proxy | 8080 | Port Caddy listens on and the public domain targets. |
| `CADDYFILE` | proxy | {
	admin off
	auto_https off
	servers {
		trusted_proxies static 0.0.0.0/0 ::/0
	}
}
:{$PORT} {
	handle_path /api/* {
		reverse_proxy {$API_UPSTREAM}
	}
	@oauth path /.well-known/oauth-authorization-server* /.well-known/oauth-protected-resource* /.well-known/openid-configuration*
	handle @oauth {
		reverse_proxy {$API_UPSTREAM}
	}
	handle {
		reverse_proxy {$WEB_UPSTREAM}
	}
}
 | Routes /api/* (prefix removed) and the OAuth discovery documents to the api, everything else to web. Matches upstream's documented path mode. |
| `API_UPSTREAM` | proxy | - | Private address of the api. |
| `WEB_UPSTREAM` | proxy | - | Private address of the web app. |
| `PORT` | api | 3000 | Port Railway healthchecks. |
| `API_URL` | api | - | Public URL of the API. Taken from the web service. |
| `APP_URL` | api | - | Public origin of the web app. Taken from the web service. |
| `API_PORT` | api | 3000 | Port the API process listens on. |
| `NODE_ENV` | api | production | Runtime mode. Keep it on production. |
| `S3_BUCKET` | api | - | Bucket that holds uploaded files. |
| `S3_REGION` | api | - | Region reported to the S3 client. |
| `S3_ENDPOINT` | api | - | Object storage endpoint for attachments. |
| `DATABASE_URL` | api | - | Postgres connection string. |
| `CLIENT_IP_HEADER` | api | x-real-ip | Header the sign-in rate limit reads the client address from. Railway's edge sets X-Real-IP. |
| `S3_ACCESS_KEY_ID` | api | - | Access key for the bucket. |
| `APP_ENCRYPTION_KEY` | api | - | Encrypts stored provider keys. Changing it makes existing ones unreadable. |
| `BETTER_AUTH_SECRET` | api | (secret) | Signs session cookies. Generated per deploy. |
| `S3_FORCE_PATH_STYLE` | api | false | Keep false for Railway buckets (virtual-host style only). |
| `S3_SECRET_ACCESS_KEY` | api | (secret) | Secret key for the bucket. |
| `WORKER_INTERNAL_TOKEN` | api | (secret) | Shared secret the worker and bot authenticate with. |
| `POSTGRES_DB` | postgres | railway | Database created on first boot. |
| `DATABASE_URL` | postgres | - | Connection string used by api, worker and bot. |
| `POSTGRES_USER` | postgres | (secret) | Superuser created on first boot. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Superuser password, generated per deploy. |
| `PORT` | web | 3001 | Port the web server listens on. |
| `API_URL` | web | - | Public URL of the API: APP_URL plus /api. Keep the two in step. |
| `APP_URL` | web | - | Public origin of the app (the proxy's domain). Change to https://your.domain after adding a custom domain to proxy. |
| `HOSTNAME` | web | :: | Bind address. :: serves the IPv6 private network the proxy uses. |
| `NODE_ENV` | web | production | Runtime mode. Keep it on production. |
| `SERVICE_URL_API` | web | - | Private address web streams media from. |
| `NODE_ENV` | bot | production | Runtime mode. Keep it on production. |
| `DATABASE_URL` | bot | - | Postgres connection string. |
| `SERVICE_URL_API` | bot | - | Private address of the API. |
| `APP_ENCRYPTION_KEY` | bot | - | Same key the api uses. |
| `WORKER_INTERNAL_TOKEN` | bot | (secret) | Shared secret for the API internal routes. |

## Configuration

- **Start command:** `/bin/sh -c "printenv CADDYFILE > /tmp/Caddyfile && exec caddy run --config /tmp/Caddyfile --adapter caddyfile"`
- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/its-a-plan-single-host)
