# Deploy Firecrawl · Quick Start on Railway

Self-hosted web scraping and crawling API for LLMs, behind an API key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/firecrawl-quick-start)

## About

Firecrawl is an open-source API that turns websites into clean markdown and structured data for LLM applications. It scrapes single pages, crawls whole sites, maps a site's URLs and searches the web. With an LLM provider connected, it also extracts structured JSON. This template runs the official self-hosted stack from the Firecrawl repository and puts an API key in front of it, so your instance is not open to the internet.

- **The upstream self-hosted stack.** It runs the same services as Firecrawl's `docker-compose.yaml`: `api`, `worker`, `playwright-service` (headless Chromium), `nuq-postgres` (the Postgres job queue), `redis` and `rabbitmq`. A small Caddy `gateway` sits in front of them.
- **Official images on moving tags.** `ghcr.io/firecrawl/firecrawl:latest`, `ghcr.io/firecrawl/playwright-service:latest`, `ghcr.io/firecrawl/nuq-postgres:latest`, `redis:alpine`, `rabbitmq:3-management` and `caddy:latest`. A redeploy picks up new releases.
- **An API key is required.** Self-hosted Firecrawl has no authentication of its own unless you run Supabase (`USE_DB_AUTHENTICATION=false` upstream). The gateway is the only public service. It answers any request without `Authorization: Bearer {FIRECRAWL_API_KEY}` with `401`. The key is generated when you deploy.
- **The queue admin UI is locked.** Bull Board is reachable only at `/admin/{BULL_AUTH_KEY}/queues`, and the 32-character key is generated at deploy time. Every other `/admin` path returns `404`, even when the request carries the API key.
- **No default passwords.** The Postgres, Redis and RabbitMQ passwords are generated. None of the data services has a public domain or a TCP proxy. All services talk over Railway's private network.
- **Durable.** Volumes hold Postgres (queue and crawl state), Redis and RabbitMQ data. Crawl results, keys and the admin UI survive a redeploy of every service.
- **A complete worker.** The `worker` service runs the same processes as upstream's all-in-one runner: the queue worker, the extract worker, five NuQ workers, the prefetch worker and the reconciler. If any one of them exits, the service restarts.
- **Healthchecks.** The gateway is checked at `/healthz`, the API at `/v0/health/liveness`, the worker at `/health` and Playwright at `/health`.
- **LLM keys are optional.** Scrape, crawl, map, batch scrape and search work without any key. Extract, the JSON format and summaries need an OpenAI-compatible key or an Ollama server.

### Getting started

1. Click Deploy. Leave the LLM fields empty if you only need scraping and crawling. The first boot takes a few minutes while the images are pulled.
2. Open the **gateway** service, then **Variables**. Copy `FIRECRAWL_API_URL` (your public URL) and `FIRECRAWL_API_KEY` (your key).
3. Check that the stack is up. This request needs no key:
   ```bash
   curl https://YOUR_DOMAIN/health
   # {"status":"ok"}
   ```
4. Scrape a page:
   ```bash
   curl -X POST https://YOUR_DOMAIN/v2/scrape \
     -H "Authorization: Bearer $FIRECRAWL_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"url":"https://example.com","formats":["markdown"]}'
   ```
5. Crawl a site. Crawls run on the worker. Start one, then poll it with the `id` it returns:
   ```bash
   curl -X POST https://YOUR_DOMAIN/v2/crawl \
     -H "Authorization: Bearer $FIRECRAWL_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"url":"https://example.com","limit":10}'

   curl https://YOUR_DOMAIN/v2/crawl/CRAWL_ID -H "Authorization: Bearer $FIRECRAWL_API_KEY"
   ```
6. Use the official SDKs. Point them at your URL and key:
   ```python
   # pip install firecrawl-py
   from firecrawl import Firecrawl

   app = Firecrawl(api_key="fc-...", api_url="https://YOUR_DOMAIN")
   doc = app.scrape("https://example.com", formats=["markdown"])
   print(doc.markdown)
   ```
   ```js
   // npm install @mendable/firecrawl-js
   import Firecrawl from "@mendable/firecrawl-js";

   const app = new Firecrawl({ apiKey: "fc-...", apiUrl: "https://YOUR_DOMAIN" });
   const doc = await app.scrape("https://example.com", { formats: ["markdown"] });
   console.log(doc.markdown);
   ```
7. Optional: open the queue admin UI at `https://YOUR_DOMAIN/admin/{BULL_AUTH_KEY}/queues`. The `BULL_AUTH_KEY` is on the **api** service.
8. Optional: to turn on extract, set `OPENAI_API_KEY` on the **api** service, or set `OLLAMA_BASE_URL` and `MODEL_NAME`. The worker reads both values from the api service. Then redeploy `api` and `worker`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| playwright-service | `ghcr.io/firecrawl/playwright-service:latest` | Worker |
| redis | `redis:alpine` | Database |
| nuq-postgres | `ghcr.io/firecrawl/nuq-postgres:latest` | Database |
| api | `ghcr.io/firecrawl/firecrawl:latest` | Worker |
| rabbitmq | `rabbitmq:3-management` | Database |
| gateway | `caddy:latest` | Web service |
| worker | `ghcr.io/firecrawl/firecrawl:latest` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | playwright-service | 3000 | Port of the browser rendering service on the private network |
| `MAX_CONCURRENT_PAGES` | playwright-service | 10 | Maximum browser pages open at once |
| `REDISPORT` | redis | 6379 | - |
| `REDISUSER` | redis | default | - |
| `REDIS_URL` | redis | - | Private connection string. family=0 lets the client use IPv4 or IPv6 |
| `REDIS_PASSWORD` | redis | (secret) | Generated Redis password |
| `POSTGRES_DB` | nuq-postgres | postgres | - |
| `DATABASE_URL` | nuq-postgres | - | Private connection string used by api and worker |
| `POSTGRES_USER` | nuq-postgres | (secret) | - |
| `POSTGRES_PASSWORD` | nuq-postgres | (secret) | Generated database password |
| `ENV` | api | local | - |
| `HOST` | api | :: | Listen on IPv4 and IPv6 so the private network can reach the API |
| `PORT` | api | 3002 | API port on the private network |
| `MODEL_NAME` | api | - | Optional. Model used for LLM features, for example gpt-4o-mini, or the Ollama model you pulled. Empty uses Firecrawl's per-feature defaults |
| `BULL_AUTH_KEY` | api | (secret) | Opens the queue admin UI at /admin/<BULL_AUTH_KEY>/queues and the /admin/ops routes. Generated; keep it alphanumeric |
| `LOGGING_LEVEL` | api | INFO | Log level: ERROR, WARN, INFO or DEBUG |
| `OPENAI_API_KEY` | api | (secret) | Optional. OpenAI (or OpenAI-compatible) API key for extract, JSON format and summaries. Scrape, crawl, map and search work without it |
| `OLLAMA_BASE_URL` | api | - | Optional. Ollama API URL, for example http://ollama.railway.internal:11434/api. When set, Ollama replaces OpenAI as the default provider; also set MODEL_NAME |
| `OPENAI_BASE_URL` | api | https://api.openai.com/v1 | Optional. Change it to use another OpenAI-compatible endpoint |
| `EXPRESS_TRUST_PROXY` | api | 1 | Trust the gateway's X-Forwarded-* headers so returned URLs use https |
| `MODEL_EMBEDDING_NAME` | api | - | Optional. Embedding model override |
| `USE_DB_AUTHENTICATION` | api | false | Upstream self-host default (no Supabase). The gateway enforces the API key instead |
| `RABBITMQ_URL` | rabbitmq | - | Private connection string used by api and worker |
| `RABBITMQ_NODENAME` | rabbitmq | rabbit@localhost | Fixed node name so the data on the volume is reused after a redeploy |
| `RABBITMQ_DEFAULT_PASS` | rabbitmq | - | Generated RabbitMQ password |
| `RABBITMQ_DEFAULT_USER` | rabbitmq | (secret) | - |
| `PORT` | gateway | 8080 | Port Caddy listens on. The public domain targets this port |
| `CADDYFILE` | gateway | {
	admin off
	persist_config off
	auto_https off
}

# Railway terminates TLS at its edge, so tell the API the client used HTTPS.
(firecrawl_api) {
	reverse_proxy {$FIRECRAWL_API_UPSTREAM} {
		header_up X-Forwarded-Proto https
	}
}

:{$PORT} {
	# Railway healthcheck: the gateway process is up.
	@healthz path /healthz
	handle @healthz {
		respond "ok" 200
	}

	# Unauthenticated liveness probe of the API behind the gateway, for uptime monitors.
	@health path /health
	handle @health {
		rewrite * /v0/health/liveness
		import firecrawl_api
	}

	# Queue admin UI (Bull Board). Reachable only with BULL_AUTH_KEY in the path.
	@queues path /admin/{$BULL_AUTH_KEY}/*
	handle @queues {
		import firecrawl_api
	}

	# Header-authenticated admin routes: Authorization: Bearer <BULL_AUTH_KEY>.
	@ops {
		path /admin/ops/*
		header Authorization "Bearer {$BULL_AUTH_KEY}"
	}
	handle @ops {
		import firecrawl_api
	}

	# Every other admin path is closed, even to API key holders.
	@admin path /admin /admin/*
	handle @admin {
		respond 404
	}

	# The Firecrawl API: Authorization: Bearer <FIRECRAWL_API_KEY>.
	@authorized {
		header Authorization "Bearer {$FIRECRAWL_API_KEY}"
		header Authorization "bearer {$FIRECRAWL_API_KEY}"
	}
	handle @authorized {
		import firecrawl_api
	}

	# CORS preflight requests carry no credentials.
	@preflight method OPTIONS
	handle @preflight {
		import firecrawl_api
	}

	handle {
		header Content-Type "application/json"
		header WWW-Authenticate "Bearer"
		respond `{"success":false,"error":"Unauthorized: send the header Authorization: Bearer <FIRECRAWL_API_KEY>"}` 401
	}
} | Gateway config. Requires the API key on every request, opens the queue UI only under /admin/<BULL_AUTH_KEY>/, returns 404 for other /admin paths |
| `BULL_AUTH_KEY` | gateway | (secret) | Queue admin key, taken from the api service |
| `FIRECRAWL_API_KEY` | gateway | (secret) | The API key. Clients send it as the header Authorization: Bearer <key>. Generated at deploy; keep it to letters, digits and dashes |
| `FIRECRAWL_API_URL` | gateway | - | Public base URL of your Firecrawl API. Use it as api_url / apiUrl in the SDKs |
| `FIRECRAWL_API_UPSTREAM` | gateway | - | Private address of the api service |
| `ENV` | worker | local | - |
| `PORT` | worker | 3006 | Health port of the first NuQ worker, used by the Railway healthcheck |
| `WORKER_PORT` | worker | 3005 | Health port of the queue worker |
| `LOGGING_LEVEL` | worker | INFO | Log level: ERROR, WARN, INFO or DEBUG |
| `OPENAI_API_KEY` | worker | (secret) | - |
| `NUQ_WORKER_COUNT` | worker | 5 | Number of NuQ worker processes. Each runs one scrape job at a time for crawls and batch scrapes |
| `EXTRACT_WORKER_PORT` | worker | 3004 | Health port of the extract worker |
| `NUQ_WORKER_START_PORT` | worker | 3006 | First health port for the NuQ workers |
| `USE_DB_AUTHENTICATION` | worker | false | - |

## Configuration

- **Start command:** `node dist/api.js`
- **Healthcheck:** `/health`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `docker-entrypoint.sh postgres -c max_wal_size=1GB -c min_wal_size=80MB -c cron.log_statement=off`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `node dist/src/index.js`
- **Healthcheck:** `/v0/health/liveness`
- **Volume:** `/var/lib/rabbitmq`
- **Start command:** `sh -c '[ -n "$FIRECRAWL_API_KEY" ] && [ -n "$BULL_AUTH_KEY" ] || { echo "gateway: FIRECRAWL_API_KEY and BULL_AUTH_KEY must be set" >&2; exit 1; }; printf "%s\n" "$CADDYFILE" > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `bash -c 'exec > >(grep --line-buffered -v "\[nuq/metrics:") 2>&1; wait_for() { u="${1#*@}"; u="${u%%/*}"; u="${u%%\?*}"; h="${u%:*}"; p="${u##*:}"; i=0; until (exec 3<>"/dev/tcp/$h/$p") 2>/dev/null; do i=$((i+1)); if [ "$i" -ge 90 ]; then echo "worker: $h:$p is not reachable, giving up"; exit 1; fi; echo "worker: waiting for $h:$p"; sleep 2; done; }; wait_for "$NUQ_RABBITMQ_URL"; wait_for "$NUQ_DATABASE_URL"; n="${NUQ_WORKER_COUNT:-5}"; base="${NUQ_WORKER_START_PORT:-3006}"; NUQ_POD_NAME=worker WORKER_PORT="${WORKER_PORT:-3005}" node dist/src/services/queue-worker.js & NUQ_POD_NAME=extract-worker EXTRACT_WORKER_PORT="${EXTRACT_WORKER_PORT:-3004}" node dist/src/services/extract-worker.js & i=0; while [ "$i" -lt "$n" ]; do NUQ_POD_NAME="nuq-worker-$i" NUQ_WORKER_PORT="$((base+i))" node dist/src/services/worker/nuq-worker.js & i=$((i+1)); done; NUQ_POD_NAME=nuq-prefetch-worker-0 NUQ_PREFETCH_REPLICAS=1 NUQ_PREFETCH_WORKER_PORT="$((base+n))" node dist/src/services/worker/nuq-prefetch-worker.js & NUQ_POD_NAME=nuq-reconciler-worker-0 NUQ_RECONCILER_WORKER_PORT="$((base+n+1))" node dist/src/services/worker/nuq-reconciler-worker.js & pids="$(echo $(jobs -p))"; echo "worker: started processes $pids"; trap "echo worker: stopping; kill -TERM $pids 2>/dev/null; wait $pids; exit 0" TERM INT; wait -n $pids; echo "worker: a process exited, stopping the others so Railway restarts the service"; kill -TERM $pids 2>/dev/null; wait $pids; exit 1'`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/firecrawl-quick-start)
