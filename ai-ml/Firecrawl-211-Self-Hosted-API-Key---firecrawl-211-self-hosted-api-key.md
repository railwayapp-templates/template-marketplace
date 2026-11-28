# Deploy Firecrawl 2.11 (Self-Hosted, API Key) on Railway

Self-hosted Firecrawl web scraper for LLMs, behind a generated API key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/firecrawl-211-self-hosted-api-key)

## About

Firecrawl turns any website into clean, LLM-ready markdown or structured data. Scrape a page, crawl a whole site, map its URLs or batch-scrape lists, with JavaScript rendering in a real browser. This template runs the open-source Firecrawl stack from the official images, behind a generated API key, so the Firecrawl SDKs, n8n, LangChain and the MCP server work with your own server.

Self-hosted Firecrawl is six services: the API with its job workers, a Playwright browser service, a Postgres job queue (NuQ, with pg_cron), Redis and RabbitMQ. Out of the box the self-hosted API has no authentication unless you also run Supabase, so an exposed server can be used by anyone. Here the Firecrawl API is private, and the only public service is a small Caddy proxy that requires `Authorization: Bearer your-api-key`, the same header the official SDKs send. The key (`fc-...`) is generated at deploy. Postgres, Redis and RabbitMQ keep their data on volumes and have generated passwords. Playwright and the databases have no public domain or TCP proxy. All images are pinned: API `ghcr.io/firecrawl/firecrawl:2.11.781`, with the matching Playwright and NuQ Postgres builds.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NuQ Postgres | `ghcr.io/firecrawl/nuq-postgres:sha-a7a63b4bfabf` | Database |
| Firecrawl | `caddy:2.11.9-alpine` | Web service |
| Playwright | `ghcr.io/firecrawl/playwright-service:sha-8b950c45c8ca` | Worker |
| Firecrawl API | `ghcr.io/firecrawl/firecrawl:2.11.781` | Worker |
| Redis | `redis:8.10` | Database |
| RabbitMQ | `rabbitmq:3.13.7-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | NuQ Postgres | postgres | Database name. Keep postgres: the queue's pg_cron jobs are configured for it |
| `DATABASE_URL` | NuQ Postgres | - | Private connection URL |
| `POSTGRES_USER` | NuQ Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | NuQ Postgres | (secret) | Postgres password (generated) |
| `PORT` | Firecrawl | 8080 | Port the proxy listens on; Railway routes the public domain and the healthcheck here |
| `CADDYFILE` | Firecrawl | {
	admin off
	auto_https off
	persist_config off
}

:{$PORT} {
	handle /healthz {
		respond "ok" 200
	}

	@authorized header_regexp Authorization "^[Bb][Ee][Aa][Rr][Ee][Rr] {$FIRECRAWL_API_KEY}$"
	handle @authorized {
		reverse_proxy {$UPSTREAM_URL} {
			flush_interval -1
			header_up X-Forwarded-Proto https
		}
	}

	handle {
		header WWW-Authenticate "Bearer"
		header Content-Type application/json
		respond `{"success":false,"error":"Unauthorized: send Authorization: Bearer YOUR_API_KEY"}` 401
	}
} | Caddy configuration written to /etc/caddy/Caddyfile at every start. {$VAR} reads a variable of this service. Default: /healthz open, every other path needs the API key |
| `UPSTREAM_URL` | Firecrawl | - | Private address of the Firecrawl API service. The proxy forwards every authorized request there |
| `FIRECRAWL_API_KEY` | Firecrawl | (secret) | API key every request must send as 'Authorization: Bearer <key>' (generated: fc- and 40 letters and digits). Use it as the API key in Firecrawl SDKs, n8n, LangChain or MCP. Change it to rotate; letters, digits, - and _ only, at least 32 characters |
| `FIRECRAWL_API_URL` | Firecrawl | - | Public HTTPS address of your Firecrawl API. Set it as the API URL (api_url / apiUrl) in SDKs and tools |
| `PORT` | Playwright | 3000 | Port of the browser service on the private network |
| `BLOCK_MEDIA` | Playwright | - | Optional. true blocks images and media to save proxy bandwidth |
| `PROXY_SERVER` | Playwright | - | Optional. Proxy for browser requests |
| `PROXY_PASSWORD` | Playwright | (secret) | Optional. Proxy password |
| `PROXY_USERNAME` | Playwright | (secret) | Optional. Proxy user |
| `MAX_CONCURRENT_PAGES` | Playwright | 10 | Maximum concurrent browser pages |
| `ENV` | Firecrawl API | local | Firecrawl environment (local = self-hosted) |
| `HOST` | Firecrawl API | :: | Address the API binds to (:: = IPv4 and IPv6, needed for Railway's private network) |
| `PORT` | Firecrawl API | 3002 | API port on the private network (the Firecrawl proxy forwards here) |
| `REDIS_URL` | Firecrawl API | - | Redis on the private network (family=0 enables IPv6) |
| `MODEL_NAME` | Firecrawl API | - | Optional. Model for LLM features (e.g. gpt-4o-mini) |
| `POSTGRES_DB` | Firecrawl API | - | NuQ Postgres database (must be postgres: pg_cron runs there) |
| `WORKER_PORT` | Firecrawl API | 3005 | Internal port of the queue worker inside the container |
| `PROXY_SERVER` | Firecrawl API | - | Optional. HTTP proxy for scraping, e.g. http://proxy:8080 |
| `LOGGING_LEVEL` | Firecrawl API | INFO | NONE, ERROR, WARN, INFO, DEBUG or TRACE |
| `POSTGRES_HOST` | Firecrawl API | - | NuQ Postgres host (private network) |
| `POSTGRES_PORT` | Firecrawl API | 5432 | NuQ Postgres port |
| `POSTGRES_USER` | Firecrawl API | (secret) | NuQ Postgres user |
| `OPENAI_API_KEY` | Firecrawl API | (secret) | Optional. OpenAI key for /extract, JSON format, summaries and other LLM features |
| `PROXY_PASSWORD` | Firecrawl API | (secret) | Optional. Proxy password |
| `PROXY_USERNAME` | Firecrawl API | (secret) | Optional. Proxy user |
| `OLLAMA_BASE_URL` | Firecrawl API | - | Optional. Ollama endpoint instead of OpenAI |
| `OPENAI_BASE_URL` | Firecrawl API | - | Optional. OpenAI-compatible endpoint (e.g. OpenRouter, LiteLLM) |
| `NUQ_RABBITMQ_URL` | Firecrawl API | - | RabbitMQ on the private network, used by the NuQ job queue |
| `NUQ_WORKER_COUNT` | Firecrawl API | 5 | NuQ scrape worker processes in the container (each takes memory; lower to save RAM) |
| `SEARXNG_ENDPOINT` | Firecrawl API | - | Optional. SearXNG URL for the /search endpoint |
| `BROWSER_POOL_SIZE` | Firecrawl API | 5 | Browser instance pool size |
| `POSTGRES_PASSWORD` | Firecrawl API | (secret) | NuQ Postgres password |
| `EXPRESS_TRUST_PROXY` | Firecrawl API | 1 | Trust one proxy hop (the Firecrawl proxy) for https links in responses |
| `EXTRACT_WORKER_PORT` | Firecrawl API | 3004 | Internal port of the extract worker inside the container |
| `MAX_CONCURRENT_JOBS` | Firecrawl API | 5 | Maximum simultaneous crawl jobs |
| `REDIS_RATE_LIMIT_URL` | Firecrawl API | - | Redis for rate limiting (same Redis) |
| `NUM_WORKERS_PER_QUEUE` | Firecrawl API | 8 | Worker processes per queue |
| `USE_DB_AUTHENTICATION` | Firecrawl API | false | Supabase-based API keys. Keep false: the Firecrawl proxy service checks the API key |
| `SELF_HOSTED_WEBHOOK_URL` | Firecrawl API | - | Optional. Webhook URL that receives crawl events |
| `CRAWL_CONCURRENT_REQUESTS` | Firecrawl API | 10 | Concurrent page requests per crawl |
| `HARNESS_STARTUP_TIMEOUT_MS` | Firecrawl API | 60000 | How long the process supervisor waits for the API and workers to start |
| `PLAYWRIGHT_MICROSERVICE_URL` | Firecrawl API | - | Playwright browser service on the private network |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `RABBITMQ_URL` | RabbitMQ | - | Private AMQP URL |
| `RABBITMQ_NODENAME` | RabbitMQ | rabbit@localhost | Fixed node name, so the data on the volume is found again after a redeploy (the hostname changes) |
| `RABBITMQ_DEFAULT_PASS` | RabbitMQ | - | RabbitMQ password (generated, set on first start) |
| `RABBITMQ_DEFAULT_USER` | RabbitMQ | (secret) | RabbitMQ user (created on first start) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'if [ ${#FIRECRAWL_API_KEY} -lt 32 ]; then echo "Firecrawl proxy: FIRECRAWL_API_KEY must be at least 32 characters" >&2; exit 1; fi; case "$FIRECRAWL_API_KEY" in *[!A-Za-z0-9_-]*) echo "Firecrawl proxy: FIRECRAWL_API_KEY may contain letters, digits, - and _ only" >&2; exit 1;; esac; if [ -z "$UPSTREAM_URL" ]; then echo "Firecrawl proxy: UPSTREAM_URL is empty" >&2; exit 1; fi; printf "%s\n" "$CADDYFILE" > /etc/caddy/Caddyfile && echo "Firecrawl proxy: forwarding to $UPSTREAM_URL" && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Healthcheck:** `/health/liveness`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/rabbitmq`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/firecrawl-211-self-hosted-api-key)
