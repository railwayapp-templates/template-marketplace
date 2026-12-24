# Deploy Firecrawl - self-hosted Apify and ScrapingBee alternative on Railway

Turn any website into LLM-ready markdown, self-hosted

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/firecrawl-2)

## About

[Firecrawl](https://www.firecrawl.dev) turns websites into clean markdown and structured data that LLMs can actually use. You send it a URL, it renders the page (JavaScript and all), strips the junk and hands back text you can drop straight into a prompt, a RAG pipeline or an agent.

This template runs the open source [Firecrawl](https://github.com/firecrawl/firecrawl) server on your own [Railway](https://railway.com) project, with an API key in front of it so only you can use it. No per-page credits, no rate plan, no sending your scraping through someone else's account.

**Railway plan:** you need the Hobby plan or higher. The Firecrawl API needs about 1.2 GB of RAM. The Free plan gives each service 0.5 GB and the trial gives 1 GB, and that is not enough.

Self-hosting Firecrawl normally means wiring up six things by hand: the API, a headless browser, Redis, Postgres, RabbitMQ and something to stop strangers from using your endpoint. The self-hosted API has no auth at all out of the box, so if you expose it, anyone can scrape on your bill.

This template does all of that for you. Every service talks over Railway's private network, data lives on volumes, and the only public door is a small gateway that checks your API key. It also fixes a few things that break on a plain self-host, like the API getting stuck when the queue restarts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8-alpine` | Database |
| API | `ghcr.io/firecrawl/firecrawl:latest` | Worker |
| Playwright | `ghcr.io/firecrawl/playwright-service:latest` | Worker |
| RabbitMQ | `rabbitmq:3.13-management` | Database |
| Postgres | `ghcr.io/firecrawl/nuq-postgres:latest` | Database |
| Gateway | `caddy:2-alpine` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Password Redis requires. Generated on deploy; the API reads it through REDIS_URL. |
| `ENV` | API | local | Self-hosted mode. |
| `HOST` | API | :: | Listen on IPv6 so Railway's private network can reach the API. |
| `PORT` | API | 3002 | API port (private only, the gateway is the public door). |
| `START_SH` | API | # Firecrawl API start script (stored in the START_SH variable on the API service).
# 1. Waits until RabbitMQ answers, so the API never starts before its queue.
# 2. Starts Firecrawl.
# 3. If RabbitMQ drops (restart, redeploy, host move), Firecrawl's queue workers
#    don't reconnect on their own and jobs hang. So we stop the whole API and let
#    Railway restart it, which brings it back clean once RabbitMQ is up again.
until node -e 'const u=new URL(process.env.NUQ_RABBITMQ_URL);require("net").connect(+u.port||5672,u.hostname).on("connect",()=>process.exit(0)).on("error",()=>process.exit(1))'; do
  echo "Waiting for RabbitMQ..."
  sleep 3
done
node dist/src/harness.js --start-docker 2>&1 | while IFS= read -r line; do
  printf '%s\n' "$line"
  case "$line" in
    *"sender connection closed"*)
      echo "Lost the RabbitMQ connection, restarting the API in 10s"
      sleep 10
      kill 0
      ;;
  esac
done
exit 1
 | Start script. Waits for RabbitMQ, starts Firecrawl, and restarts the API if the queue connection drops. Leave as is. |
| `REDIS_URL` | API | - | Redis for caching and locks. |
| `MODEL_NAME` | API | - | Optional. Model for AI features, for example gpt-4o-mini. |
| `POSTGRES_DB` | API | - | Job database name. |
| `WORKER_PORT` | API | 3005 | Internal worker port. |
| `PROXY_SERVER` | API | - | Optional. Proxy for scraping, like http://host:port. |
| `BULL_AUTH_KEY` | API | (secret) | Key for the queue admin page at /admin/<key>/queues, generated on deploy. |
| `LOGGING_LEVEL` | API | INFO | Log level: DEBUG, INFO, WARN or ERROR. |
| `POSTGRES_HOST` | API | - | Job database host. |
| `POSTGRES_PORT` | API | 5432 | Job database port. |
| `POSTGRES_USER` | API | (secret) | Job database user. |
| `OPENAI_API_KEY` | API | (secret) | Optional. Turns on AI features like /v2/extract and JSON output. |
| `PROXY_PASSWORD` | API | (secret) | Optional. Proxy password. |
| `PROXY_USERNAME` | API | (secret) | Optional. Proxy username. |
| `NUQ_RABBITMQ_URL` | API | - | RabbitMQ job queue. |
| `SEARXNG_ENDPOINT` | API | - | Optional. Your SearXNG URL to power /v2/search. |
| `BROWSER_POOL_SIZE` | API | 5 | Browser pool size. |
| `POSTGRES_PASSWORD` | API | (secret) | Job database password. |
| `MAX_CONCURRENT_JOBS` | API | 5 | Scrape jobs running at once. Raise it if you give the API more RAM. |
| `REDIS_RATE_LIMIT_URL` | API | - | Redis for rate limits. |
| `NUM_WORKERS_PER_QUEUE` | API | 8 | Workers per queue. |
| `USE_DB_AUTHENTICATION` | API | false | Off for self-hosting. Auth is handled by the gateway's API key. |
| `CRAWL_CONCURRENT_REQUESTS` | API | 10 | Parallel requests per crawl. |
| `PLAYWRIGHT_MICROSERVICE_URL` | API | - | Headless browser service for JS-heavy pages. |
| `PORT` | Playwright | 3000 | Port of the headless browser service. |
| `BLOCK_MEDIA` | Playwright | true | Skip images, video and fonts while rendering pages. Faster and cheaper. |
| `MAX_CONCURRENT_PAGES` | Playwright | 10 | How many browser pages can render at once. |
| `RABBITMQ_NODENAME` | RabbitMQ | rabbit@localhost | Fixed node name so the queue data on the volume survives redeploys. |
| `RABBITMQ_DEFAULT_PASS` | RabbitMQ | - | RabbitMQ password, generated on deploy. |
| `RABBITMQ_DEFAULT_USER` | RabbitMQ | (secret) | RabbitMQ user for the Firecrawl job queue. |
| `POSTGRES_DB` | Postgres | postgres | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Postgres user for Firecrawl's job database. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password, generated on deploy. |
| `PORT` | Gateway | 8080 | Port the gateway listens on. Railway's public domain points here. |
| `UPSTREAM` | Gateway | - | Where the gateway forwards authorized requests (the Firecrawl API over the private network). |
| `CADDYFILE` | Gateway | {
	admin off
}

:{$PORT:8080} {
	handle /health {
		respond "ok" 200
	}

	# CORS preflight carries no Authorization header, so let it through to the API
	@unauthorized {
		not method OPTIONS
		not header Authorization "Bearer {$FIRECRAWL_API_KEY}"
	}
	handle @unauthorized {
		header Content-Type application/json
		respond `{"success":false,"error":"Unauthorized: send Authorization: Bearer <FIRECRAWL_API_KEY>"}` 401
	}

	handle {
		reverse_proxy {$UPSTREAM} {
			# keep long scrapes and crawls from timing out at the proxy
			transport http {
				read_timeout 300s
				write_timeout 300s
			}
		}
	}
}
 | Caddy config for the API key gateway. The start command writes it to disk. Leave as is unless you know Caddy. |
| `FIRECRAWL_API_KEY` | Gateway | (secret) | Your API key. Send it as Authorization: Bearer <key> on every request. |

## Configuration

- **Start command:** `/bin/sh -c "exec redis-server --bind '*' '-::*' --requirepass $REDIS_PASSWORD --appendonly yes --dir /data"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'printf "%s" "$START_SH" > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/health/readiness`
- **Volume:** `/var/lib/rabbitmq`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'printf "%s" "$CADDYFILE" > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/firecrawl-2)
