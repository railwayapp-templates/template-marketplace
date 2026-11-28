# Deploy Knowhere on Railway

Self-hosted document parsing and agentic RAG ingestion API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/knowhere)

## About

[Knowhere](https://github.com/Ontos-AI/knowhere) is an open-source document parsing and agentic RAG ingestion engine by Ontos AI. It turns PDFs, Office files, spreadsheets, images, audio and video into structured, retrieval-ready chunks, and serves them to AI agents through a REST API, official Node.js and Python SDKs, and an MCP endpoint. This template runs the official self-hosted package from [Knowhere Self-Hosted](https://github.com/Ontos-AI/knowhere-self-hosted).

This template runs the official `ghcr.io/ontos-ai/knowhere` image (API, Celery worker and dashboard in one container) behind a small Caddy gateway that adds authentication.

- **Knowhere**: API (port 5005), parsing worker and Next.js dashboard (port 3000). Private only, no public domain.
- **Gateway**: Caddy reverse proxy, the only public service. The dashboard is protected by HTTP basic auth; the REST API (`/v1`, `/v2`) and MCP endpoint (`/mcp`) are reachable with Knowhere API keys only. The unauthenticated guest-registration and internal storage-event routes are blocked.
- **Postgres** and **Redis**: Railway's official database templates (accounts, jobs, Celery broker).
- **Storage bucket**: a Railway S3-compatible bucket for uploads and parsing results. Bucket CORS is configured automatically on every deploy.
- **Volume** at `/data` on the Knowhere service: user data and the model cache.
- **Generated secrets**: gateway password, `SECRET_KEY`, `BETTER_AUTH_SECRET`, token secrets and the storage webhook token.

**After deploy:**

1. Open the Gateway service, copy `BASIC_AUTH_PASSWORD` from its Variables tab, then open the Gateway public URL and log in as `admin` with that password.
2. Create your Knowhere account on the sign-up page. Anyone who knows the gateway password can create an account, so share it only with your team.
3. Create an API key in the dashboard and point an SDK at `https://YOUR-RAILWAY-DOMAIN` (the Gateway URL). The API health check is `https://YOUR-RAILWAY-DOMAIN/health`.
4. Model keys live on the Knowhere service: `DS_KEY` (DeepSeek, used for text, hierarchy and agent retrieval), `MINERU_API_KEYS` (needed to parse PDFs), and optionally `VERCEL_KEY` (page-image embeddings) or `ALI_API_KEYS` (DashScope, also needed for audio/video transcription). Markdown, text and HTML parse without MinerU.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gateway | `caddy:2.10-alpine` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Knowhere | `ghcr.io/ontos-ai/knowhere:latest` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Gateway | 8080 | Port Caddy listens on |
| `APP_HOST` | Gateway | - | Private host of the Knowhere service |
| `CADDYFILE` | Gateway | {
	admin off
	auto_https off
}

:{$PORT} {
	@gatewayhealth path /gateway_health
	handle @gatewayhealth {
		respond "OK" 200
	}

	@blocked path /v1/guest /v1/guest/* /v1/internal /v1/internal/* /v1/webhooks/qstash/*
	handle @blocked {
		respond "Forbidden" 403
	}

	@api path /health /v1/* /v2/* /mcp /mcp/*
	handle @api {
		reverse_proxy {$APP_HOST}:5005
	}

	handle {
		basic_auth {
			{$BASIC_AUTH_USER} {$BASIC_AUTH_HASH}
		}
		reverse_proxy {$APP_HOST}:3000
	}
}
 | Caddy configuration: basic auth on the dashboard, API-key-only API routes, guest/internal routes blocked |
| `BASIC_AUTH_USER` | Gateway | (secret) | Dashboard basic-auth username |
| `BASIC_AUTH_PASSWORD` | Gateway | (secret) | Dashboard basic-auth password (generated) |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Knowhere | 3000 | Dashboard port used for the Railway healthcheck |
| `DS_KEY` | Knowhere | - | DeepSeek API key for the LLM steps of parsing. Optional: without it parsing still runs and LLM enrichment is skipped. Add it any time. |
| `S3_TYPE` | Knowhere | s3 | Storage backend type |
| `S3_REGION` | Knowhere | - | Bucket region |
| `REDIS_HOST` | Knowhere | - | Redis host |
| `REDIS_PORT` | Knowhere | - | Redis port |
| `S3_USE_SSL` | Knowhere | true | Use HTTPS for the bucket |
| `SECRET_KEY` | Knowhere | (secret) | API signing secret |
| `VERCEL_KEY` | Knowhere | - | Vercel AI Gateway key for page-image embeddings |
| `DB_SSL_MODE` | Knowhere | disable | Postgres SSL mode (private network) |
| `IMAGE_MODEL` | Knowhere | deepseek-flash | Vision model |
| `POSTGRES_DB` | Knowhere | - | Postgres database |
| `ALI_API_KEYS` | Knowhere | (secret) | Alibaba DashScope API key(s); alternative LLM provider and audio/video transcription |
| `NORMOL_MODEL` | Knowhere | deepseek-flash | Main text model |
| `POSTGRES_HOST` | Knowhere | - | Postgres host |
| `POSTGRES_PORT` | Knowhere | - | Postgres port |
| `POSTGRES_USER` | Knowhere | (secret) | Postgres user |
| `REDISCLI_AUTH` | Knowhere | - | Lets the startup redis-cli readiness check authenticate |
| `CURSOR_API_KEY` | Knowhere | (secret) | Cursor API key, only if AGENT_EXPLORE_HARNESS=cursor_sdk |
| `REDIS_PASSWORD` | Knowhere | (secret) | Redis password |
| `S3_BUCKET_NAME` | Knowhere | - | Bucket name |
| `MINERU_API_KEYS` | Knowhere | (secret) | MinerU API key(s), comma separated; needed to parse PDFs |
| `S3_ENDPOINT_URL` | Knowhere | - | Bucket S3 endpoint |
| `API_DATABASE_URL` | Knowhere | - | Async database URL for the API and worker |
| `CELERY_REDIS_URL` | Knowhere | - | Celery broker and result backend URL |
| `S3_ACCESS_KEY_ID` | Knowhere | - | Bucket access key |
| `POSTGRES_PASSWORD` | Knowhere | (secret) | Postgres password |
| `S3_PRIVATE_DOMAIN` | Knowhere | - | Bucket endpoint used for object access |
| `S3_RESULTS_BUCKET` | Knowhere | - | Bucket for results (results/ prefix) |
| `S3_UPLOADS_BUCKET` | Knowhere | - | Bucket for uploads (uploads/ prefix) |
| `TELEMETRY_ENABLED` | Knowhere | false | Anonymous product telemetry (set true to opt in) |
| `BETTER_AUTH_SECRET` | Knowhere | (secret) | Dashboard session secret |
| `HIERARCHY_LLM_MODEL` | Knowhere | deepseek-flash | Heading hierarchy model |
| `S3_ADDRESSING_STYLE` | Knowhere | virtual | Bucket URL style |
| `DASHBOARD_PUBLIC_URL` | Knowhere | - | Public URL users open (the Gateway) |
| `S3_SECRET_ACCESS_KEY` | Knowhere | (secret) | Bucket secret key |
| `AGENT_EXPLORE_HARNESS` | Knowhere | openai | Agent retrieval mode: openai (uses DS_KEY/ALI_API_KEYS) or cursor_sdk |
| `S3_WEBHOOK_AUTH_TOKEN` | Knowhere | (secret) | Auth token for storage event webhooks |
| `DASHBOARD_DATABASE_URL` | Knowhere | - | Database URL for the dashboard |
| `USERS_VERIFY_TOKEN_SECRET` | Knowhere | (secret) | Email verification token secret |
| `USERS_RESET_PASSWORD_TOKEN_SECRET` | Knowhere | (secret) | Password reset token secret |
| `SELF_HOSTED_CREATE_STORAGE_BUCKETS` | Knowhere | false | The Railway bucket already exists |
| `SELF_HOSTED_CONFIGURE_STORAGE_EVENTS` | Knowhere | false | Railway buckets have no SNS events; uploads are confirmed via the API |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Start command:** `sh -c 'export BASIC_AUTH_HASH="$(caddy hash-password --plaintext "$BASIC_AUTH_PASSWORD")" && printf "%s\n" "$CADDYFILE" > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/gateway_health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/usr/bin/tini -- /usr/local/bin/knowhere-self-hosted-entrypoint`
- **Healthcheck:** `/login`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`

**Category:** AI/ML · **Tags:** document-parsing, rag, ai

[View on Railway →](https://railway.com/deploy/knowhere)
