# Deploy Dify · Quick Start on Railway

Open-source LLM app and agent platform with workflows, RAG and plugins

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dify-quick-start)

## About

Dify is an open-source platform for building LLM apps: chatbots, agents, RAG over your own documents, and visual workflows, with a published API for each app. This template runs the full self-hosted stack from Dify's official `docker-compose.yaml` on Railway. It uses the official images, closes public sign-up, creates your admin account on first start and keeps everything on the private network except one HTTPS domain.

- **The complete upstream stack.** API, Celery worker, Celery beat, web console, code sandbox, plugin daemon, agent backend, agent sandbox and SSRF proxy. These are the same services and settings as upstream `docker/docker-compose.yaml`, with a small Caddy router in place of nginx using the same routes.
- **One public domain.** The router is the only service with a domain. The console, `/console/api`, `/api`, `/v1` (Service API), `/files`, `/mcp`, `/triggers`, `/socket.io` and plugin endpoints (`/e/...`) all share one origin, so Dify's cookie login works without cross-site settings. Every other service talks over `*.railway.internal`.
- **No default login.** The admin account is created from `ADMIN_EMAIL` with a generated password. `/install` is locked by a generated `INIT_PASSWORD`, and public sign-up and workspace creation are off.
- **All secrets generated.** These include `SECRET_KEY`, the plugin daemon key, the inner API key, the sandbox key, the agent tokens and the Postgres and Redis passwords. They are stored as variables, so they survive redeploys.
- **Outbound traffic is filtered.** HTTP requests from workflows, the code sandbox and the agent sandbox go through Squid, which blocks private, loopback, link-local and cloud-metadata addresses. Plugin signature checks are on, so only marketplace-signed plugins install.
- **Durable storage.**
  - Postgres with pgvector holds metadata, knowledge-base vectors and the plugin database, on a volume.
  - Redis runs on a volume.
  - Uploads and tenant encryption keys go to a Railway bucket (S3).
  - Installed plugins and the agent sandbox home have their own volumes.
- **Tracks upstream.** Images use `:latest` (the plugin daemon uses `latest-local`), and database migrations run automatically when the API starts.

### Getting started

1. Enter `ADMIN_EMAIL` (the only input) and deploy. The first start takes a few minutes while the API runs database migrations.
2. Open the **API** service, then **Variables**, and copy `ADMIN_PASSWORD`.
3. Open the **Dify** service's public URL and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`. Change the password under **Settings → Account**.
4. Go to **Settings → Model Provider**, install a provider plugin from the marketplace (OpenAI, Anthropic, Gemini, Ollama, …) and add your API key.
5. In **Studio**, create an app (chatbot, agent or workflow), test it, publish it, and call it through the Service API at `https://YOUR_DOMAIN/v1` with an app API key.
6. If you left `ADMIN_EMAIL` empty, open `https://YOUR_DOMAIN/install`, enter `INIT_PASSWORD` from the API service's variables and create the admin there.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Agent-Sandbox | `langgenius/dify-agent-local-sandbox:latest` | Database |
| Redis | `redis:8.2` | Database |
| Worker-Beat | `langgenius/dify-api:latest` | Worker |
| Worker | `langgenius/dify-api:latest` | Worker |
| Web | `langgenius/dify-web:latest` | Worker |
| Postgres | `pgvector/pgvector:pg18` | Database |
| Sandbox | `langgenius/dify-sandbox:latest` | Worker |
| Agent-Backend | `langgenius/dify-agent-backend:latest` | Worker |
| SSRF-Proxy | `ubuntu/squid:latest` | Worker |
| Dify | `caddy:latest` | Web service |
| API | `langgenius/dify-api:latest` | Worker |
| Plugin-Daemon | `langgenius/dify-plugin-daemon:latest-local` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOME` | Agent-Sandbox | /home/dify | Home directory, on the volume. |
| `PORT` | Agent-Sandbox | 5004 | Agent sandbox port, used by the healthcheck. |
| `NO_PROXY` | Agent-Sandbox | localhost,127.0.0.1 | Only loopback skips the proxy (upstream value). |
| `HTTP_PROXY` | Agent-Sandbox | - | Outbound HTTP goes through the SSRF proxy. |
| `HTTPS_PROXY` | Agent-Sandbox | - | Outbound HTTPS goes through the SSRF proxy. |
| `SHELLCTL_AUTH_TOKEN` | Agent-Sandbox | (secret) | Token the agent backend uses to call this sandbox. |
| `SHELLCTL_ENABLE_PATH_ISOLATION` | Agent-Sandbox | true | Keeps each run in its own directory (upstream value). |
| `REDISHOST` | Redis | - | Private host. |
| `REDISPORT` | Redis | 6379 | Port. |
| `REDISUSER` | Redis | default | User. |
| `REDIS_URL` | Redis | - | Private connection URL. |
| `REDISPASSWORD` | Redis | (secret) | Password for other services. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated at deploy. |
| `MODE` | Worker-Beat | beat | Runs Celery beat, the scheduler for periodic tasks. |
| `DB_HOST` | Worker-Beat | - | Postgres host on the private network. |
| `DB_PORT` | Worker-Beat | - | Postgres port. |
| `DB_TYPE` | Worker-Beat | postgresql | Metadata database type. |
| `REDIS_DB` | Worker-Beat | 0 | Redis database for cache and locks. |
| `REDIS_HOST` | Worker-Beat | - | Redis host on the private network. |
| `REDIS_PORT` | Worker-Beat | - | Redis port. |
| `SECRET_KEY` | Worker-Beat | (secret) | Same key as the API. |
| `DB_DATABASE` | Worker-Beat | - | Database that holds Dify's metadata. |
| `DB_PASSWORD` | Worker-Beat | (secret) | Postgres password. |
| `DB_USERNAME` | Worker-Beat | (secret) | Postgres user. |
| `REDIS_PASSWORD` | Worker-Beat | (secret) | Redis password. |
| `CELERY_BROKER_URL` | Worker-Beat | - | Celery broker (Redis database 1). |
| `MIGRATION_ENABLED` | Worker-Beat | false | The API service runs migrations. |
| `MODE` | Worker | worker | Runs the Celery worker (indexing, workflows, mail, cleanup). |
| `DB_HOST` | Worker | - | Postgres host on the private network. |
| `DB_PORT` | Worker | - | Postgres port. |
| `DB_TYPE` | Worker | postgresql | Metadata database type. |
| `REDIS_DB` | Worker | 0 | Redis database for cache and locks. |
| `FILES_URL` | Worker | - | Base URL for signed file links shown to browsers. |
| `S3_REGION` | Worker | - | Bucket region. |
| `REDIS_HOST` | Worker | - | Redis host on the private network. |
| `REDIS_PORT` | Worker | - | Redis port. |
| `SECRET_KEY` | Worker | (secret) | Same key as the API. |
| `APP_WEB_URL` | Worker | - | Base URL of published web apps. |
| `DB_DATABASE` | Worker | - | Database that holds Dify's metadata. |
| `DB_PASSWORD` | Worker | (secret) | Postgres password. |
| `DB_USERNAME` | Worker | (secret) | Postgres user. |
| `S3_ENDPOINT` | Worker | - | Bucket S3 endpoint. |
| `TRIGGER_URL` | Worker | - | Base URL for workflow trigger webhooks. |
| `STORAGE_TYPE` | Worker | s3 | Uploads, generated files and tenant keys go to the Railway bucket. |
| `VECTOR_STORE` | Worker | pgvector | Knowledge-base vectors live in the same Postgres (pgvector image). |
| `PGVECTOR_HOST` | Worker | - | pgvector host. |
| `PGVECTOR_PORT` | Worker | - | pgvector port. |
| `PGVECTOR_USER` | Worker | (secret) | pgvector user. |
| `S3_ACCESS_KEY` | Worker | - | Bucket access key. |
| `S3_SECRET_KEY` | Worker | (secret) | Bucket secret key. |
| `REDIS_PASSWORD` | Worker | (secret) | Redis password. |
| `S3_BUCKET_NAME` | Worker | - | Bucket name. |
| `CONSOLE_API_URL` | Worker | - | Public console API base URL. |
| `CONSOLE_WEB_URL` | Worker | - | Public console URL (also the CORS origin). |
| `SERVICE_API_URL` | Worker | - | Base URL shown for the Service API. |
| `S3_ADDRESS_STYLE` | Worker | virtual | Railway buckets use virtual-host style URLs. |
| `CELERY_BROKER_URL` | Worker | - | Celery broker (Redis database 1). |
| `MIGRATION_ENABLED` | Worker | false | The API service runs migrations. |
| `PGVECTOR_DATABASE` | Worker | - | pgvector database. |
| `PGVECTOR_PASSWORD` | Worker | (secret) | pgvector password. |
| `PLUGIN_DAEMON_KEY` | Worker | - | Key the API uses to call the plugin daemon. |
| `PLUGIN_DAEMON_URL` | Worker | - | Plugin daemon URL. |
| `INTERNAL_FILES_URL` | Worker | - | Private URL the plugin daemon and sandboxes use to fetch files. |
| `SSRF_PROXY_HTTP_URL` | Worker | - | Outbound HTTP from workflows goes through the SSRF proxy. |
| `CELERY_WORKER_AMOUNT` | Worker | 4 | Worker concurrency (upstream value). |
| `SSRF_PROXY_HTTPS_URL` | Worker | - | Outbound HTTPS from workflows goes through the SSRF proxy. |
| `ENDPOINT_URL_TEMPLATE` | Worker | - | Public URL pattern for plugin endpoints (routed to the plugin daemon). |
| `AGENT_BACKEND_BASE_URL` | Worker | - | Agent backend URL. |
| `CODE_EXECUTION_API_KEY` | Worker | (secret) | Code sandbox API key. |
| `S3_USE_AWS_MANAGED_IAM` | Worker | false | Use the access keys above, not an AWS IAM role. |
| `AGENT_BACKEND_API_TOKEN` | Worker | (secret) | Token for the agent backend. |
| `CODE_EXECUTION_ENDPOINT` | Worker | - | Code sandbox URL. |
| `INNER_API_KEY_FOR_PLUGIN` | Worker | (secret) | Same key as the API. |
| `NEXT_PUBLIC_ENABLE_AGENT_V2` | Worker | true | Enables the Agent v2 runtime, as upstream compose does. |
| `PORT` | Web | 3000 | Web port, used by the router and the healthcheck. |
| `HOSTNAME` | Web | :: | Bind the Next.js server on IPv6 for the private network. |
| `APP_API_URL` | Web | - | Public web-app API base URL the browser calls. |
| `CONSOLE_API_URL` | Web | - | Public console API base URL the browser calls. |
| `CONSOLE_WEB_URL` | Web | - | Public console URL. |
| `NEXT_PUBLIC_SOCKET_URL` | Web | - | WebSocket URL for live collaboration (served by the API at /socket.io). |
| `SERVER_CONSOLE_API_URL` | Web | - | Private API URL for server-side requests. |
| `NEXT_TELEMETRY_DISABLED` | Web | 1 | Turns off Next.js telemetry. |
| `NEXT_PUBLIC_ENABLE_AGENT_V2` | Web | true | Shows the Agent v2 features, as upstream compose does. |
| `POSTGRES_DB` | Postgres | dify | Database created on first start. |
| `DATABASE_URL` | Postgres | - | Private connection URL. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated at deploy. |
| `PORT` | Sandbox | 8194 | Sandbox port, used by the healthcheck. |
| `API_KEY` | Sandbox | (secret) | Key the API uses to call the code sandbox. |
| `GIN_MODE` | Sandbox | release | Production mode. |
| `HTTP_PROXY` | Sandbox | - | SSRF proxy for sandboxed code. |
| `HTTPS_PROXY` | Sandbox | - | SSRF proxy for sandboxed code. |
| `SANDBOX_PORT` | Sandbox | 8194 | Sandbox listen port. |
| `ENABLE_NETWORK` | Sandbox | true | Lets sandboxed code make HTTP calls through the SSRF proxy. |
| `WORKER_TIMEOUT` | Sandbox | 15 | Max seconds per code run. |
| `PORT` | Agent-Backend | 5050 | Agent backend port, used by the healthcheck. |
| `DIFY_AGENT_API_TOKEN` | Agent-Backend | (secret) | Token the API and worker use to call the agent backend. |
| `DIFY_AGENT_REDIS_URL` | Agent-Backend | - | Agent run state (Redis database 2). |
| `DIFY_AGENT_INNER_API_KEY` | Agent-Backend | (secret) | Inner API key. |
| `DIFY_AGENT_INNER_API_URL` | Agent-Backend | - | Private API URL. |
| `DIFY_AGENT_RUNTIME_BACKEND` | Agent-Backend | local | Runs agent tools in the Agent-Sandbox service. |
| `DIFY_AGENT_PLUGIN_DAEMON_URL` | Agent-Backend | - | Plugin daemon URL. |
| `DIFY_AGENT_SERVER_SECRET_KEY` | Agent-Backend | (secret) | Root key for agent stub tokens: 43 base64url characters (32 bytes). |
| `DIFY_AGENT_STUB_API_BASE_URL` | Agent-Backend | - | Agent stub URL the sandbox calls back. |
| `DIFY_AGENT_PLUGIN_DAEMON_API_KEY` | Agent-Backend | (secret) | Plugin daemon key. |
| `DIFY_AGENT_LOCAL_SANDBOX_ENDPOINT` | Agent-Backend | - | Agent sandbox URL. |
| `DIFY_AGENT_SANDBOX_FILES_BASE_URL` | Agent-Backend | - | Where the sandbox fetches files from. |
| `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` | Agent-Backend | (secret) | Agent sandbox token. |
| `SQUID_CONF` | SSRF-Proxy | - | Squid config, written to /etc/squid/squid.conf at start. Blocks private and metadata addresses. |
| `PORT` | Dify | 8080 | Router port. The public domain points here. |
| `CADDYFILE` | Dify | {
	admin off
	auto_https off
	persist_config off
	servers {
		trusted_proxies static 0.0.0.0/0 ::/0
	}
}

# Pass the real client IP (Railway's edge sets it as the first X-Forwarded-For entry).
(client_ip) {
	header_up X-Forwarded-For {client_ip}
	header_up X-Real-IP {client_ip}
}

:{$PORT} {
	request_body {
		max_size 100MB
	}

	handle /healthz {
		respond "ok" 200
	}

	@plugin path /e/*
	handle @plugin {
		reverse_proxy {$PLUGIN_DAEMON_UPSTREAM} {
			import client_ip
			header_up Dify-Hook-Url "{header.X-Forwarded-Proto}://{host}{uri}"
		}
	}

	@api path /console/api /console/api/* /api /api/* /v1 /v1/* /openapi /openapi/* /files /files/* /mcp /mcp/* /triggers /triggers/* /callbacks/human-input/v2/im/* /socket.io/*
	handle @api {
		reverse_proxy {$API_UPSTREAM} {
			import client_ip
		}
	}

	handle {
		reverse_proxy {$WEB_UPSTREAM} {
			import client_ip
		}
	}
}
 | Caddy config, written to /etc/caddy/Caddyfile at start. Same routes as upstream nginx. |
| `API_UPSTREAM` | Dify | - | API address on the private network. |
| `WEB_UPSTREAM` | Dify | - | Web address on the private network. |
| `DIFY_PUBLIC_URL` | Dify | - | Public base URL used by all services. |
| `DIFY_PUBLIC_HOST` | Dify | - | Public host name. If you add a custom domain, set it here and redeploy; every other service follows. |
| `PLUGIN_DAEMON_UPSTREAM` | Dify | - | Plugin daemon address on the private network. |
| `MODE` | API | api | Runs the API server (gunicorn). |
| `PORT` | API | 5001 | API port, used by the healthcheck. |
| `DB_HOST` | API | - | Postgres host on the private network. |
| `DB_PORT` | API | - | Postgres port. |
| `DB_TYPE` | API | postgresql | Metadata database type. |
| `REDIS_DB` | API | 0 | Redis database for cache and locks. |
| `FILES_URL` | API | - | Base URL for signed file links shown to browsers. |
| `S3_REGION` | API | - | Bucket region. |
| `REDIS_HOST` | API | - | Redis host on the private network. |
| `REDIS_PORT` | API | - | Redis port. |
| `SECRET_KEY` | API | (secret) | Signs sessions and encrypts stored credentials. Never change it after the first deploy. |
| `ADMIN_EMAIL` | API | - | Email for the first admin account. If set, the admin is created on first start. Leave empty to set up at /install with INIT_PASSWORD. |
| `APP_WEB_URL` | API | - | Base URL of published web apps. |
| `DB_DATABASE` | API | - | Database that holds Dify's metadata. |
| `DB_PASSWORD` | API | (secret) | Postgres password. |
| `DB_USERNAME` | API | (secret) | Postgres user. |
| `S3_ENDPOINT` | API | - | Bucket S3 endpoint. |
| `TRIGGER_URL` | API | - | Base URL for workflow trigger webhooks. |
| `STORAGE_TYPE` | API | s3 | Uploads, generated files and tenant keys go to the Railway bucket. |
| `VECTOR_STORE` | API | pgvector | Knowledge-base vectors live in the same Postgres (pgvector image). |
| `INIT_PASSWORD` | API | (secret) | Password for the /install page if you set up the admin by hand. Max 30 characters. |
| `PGVECTOR_HOST` | API | - | pgvector host. |
| `PGVECTOR_PORT` | API | - | pgvector port. |
| `PGVECTOR_USER` | API | (secret) | pgvector user. |
| `S3_ACCESS_KEY` | API | - | Bucket access key. |
| `S3_SECRET_KEY` | API | (secret) | Bucket secret key. |
| `ADMIN_PASSWORD` | API | (secret) | Password for the first admin account, generated at deploy. Change it in Settings after the first login. |
| `REDIS_PASSWORD` | API | (secret) | Redis password. |
| `S3_BUCKET_NAME` | API | - | Bucket name. |
| `CONSOLE_API_URL` | API | - | Public console API base URL. |
| `CONSOLE_WEB_URL` | API | - | Public console URL (also the CORS origin). |
| `SERVICE_API_URL` | API | - | Base URL shown for the Service API. |
| `GUNICORN_TIMEOUT` | API | 360 | Request timeout in seconds (upstream value). |
| `S3_ADDRESS_STYLE` | API | virtual | Railway buckets use virtual-host style URLs. |
| `CELERY_BROKER_URL` | API | - | Celery broker (Redis database 1). |
| `DIFY_BIND_ADDRESS` | API | [::] | Bind on IPv6 so the router and plugin daemon reach the API over the private network. |
| `MIGRATION_ENABLED` | API | true | Runs database migrations on start. Only the API service runs them. |
| `PGVECTOR_DATABASE` | API | - | pgvector database. |
| `PGVECTOR_PASSWORD` | API | (secret) | pgvector password. |
| `PLUGIN_DAEMON_KEY` | API | - | Key the API uses to call the plugin daemon. |
| `PLUGIN_DAEMON_URL` | API | - | Plugin daemon URL. |
| `INTERNAL_FILES_URL` | API | - | Private URL the plugin daemon and sandboxes use to fetch files. |
| `SSRF_PROXY_HTTP_URL` | API | - | Outbound HTTP from workflows goes through the SSRF proxy. |
| `SSRF_PROXY_HTTPS_URL` | API | - | Outbound HTTPS from workflows goes through the SSRF proxy. |
| `ENDPOINT_URL_TEMPLATE` | API | - | Public URL pattern for plugin endpoints (routed to the plugin daemon). |
| `AGENT_BACKEND_BASE_URL` | API | - | Agent backend URL. |
| `CODE_EXECUTION_API_KEY` | API | (secret) | Code sandbox API key. |
| `S3_USE_AWS_MANAGED_IAM` | API | false | Use the access keys above, not an AWS IAM role. |
| `AGENT_BACKEND_API_TOKEN` | API | (secret) | Token for the agent backend. |
| `CODE_EXECUTION_ENDPOINT` | API | - | Code sandbox URL. |
| `INNER_API_KEY_FOR_PLUGIN` | API | (secret) | Shared key the plugin daemon and agent backend use to call the API's inner endpoints. |
| `SERVER_WORKER_CONNECTIONS` | API | 1000 | Concurrent connections per worker (upstream value). |
| `NEXT_PUBLIC_ENABLE_AGENT_V2` | API | true | Enables the Agent v2 runtime, as upstream compose does. |
| `RESPECT_XFORWARD_HEADERS_ENABLED` | API | true | Trust X-Forwarded-* from the router so links and cookies use https. |
| `PORT` | Plugin-Daemon | 5002 | Plugin daemon port, used by the healthcheck. |
| `DB_HOST` | Plugin-Daemon | - | Postgres host. |
| `DB_PORT` | Plugin-Daemon | - | Postgres port. |
| `DB_TYPE` | Plugin-Daemon | postgresql | Plugin metadata database type. |
| `REDIS_HOST` | Plugin-Daemon | - | Redis host. |
| `REDIS_PORT` | Plugin-Daemon | - | Redis port. |
| `SERVER_KEY` | Plugin-Daemon | - | Key the API and agent backend use to call the plugin daemon. |
| `DB_DATABASE` | Plugin-Daemon | dify_plugin | Separate database for plugins. The daemon creates it on first start. |
| `DB_PASSWORD` | Plugin-Daemon | (secret) | Postgres password. |
| `DB_SSL_MODE` | Plugin-Daemon | disable | Private network traffic, no TLS. |
| `DB_USERNAME` | Plugin-Daemon | (secret) | Postgres user. |
| `SERVER_PORT` | Plugin-Daemon | 5002 | Plugin daemon listen port. |
| `REDIS_PASSWORD` | Plugin-Daemon | (secret) | Redis password. |
| `DIFY_INNER_API_KEY` | Plugin-Daemon | (secret) | Same inner API key as the API. |
| `DIFY_INNER_API_URL` | Plugin-Daemon | - | Private API URL for plugin callbacks. |
| `PLUGIN_STORAGE_TYPE` | Plugin-Daemon | local | Plugin packages are kept on this service's volume. |
| `PLUGIN_WORKING_PATH` | Plugin-Daemon | /app/storage/cwd | Where installed plugins and their Python environments live. |
| `PLUGIN_INSTALLED_PATH` | Plugin-Daemon | plugin | Installed plugin directory under the storage root. |
| `MAX_PLUGIN_PACKAGE_SIZE` | Plugin-Daemon | 52428800 | Max plugin package size in bytes (50 MB). |
| `PLUGIN_MEDIA_CACHE_PATH` | Plugin-Daemon | assets | Plugin media cache directory under the storage root. |
| `PYTHON_ENV_INIT_TIMEOUT` | Plugin-Daemon | 120 | Seconds allowed to build a plugin's Python environment. |
| `FORCE_VERIFYING_SIGNATURE` | Plugin-Daemon | true | Only install plugins signed by the Dify marketplace. |
| `PLUGIN_PACKAGE_CACHE_PATH` | Plugin-Daemon | plugin_packages | Package cache directory under the storage root. |
| `PLUGIN_STORAGE_LOCAL_ROOT` | Plugin-Daemon | /app/storage | Volume mount path. |
| `PLUGIN_MAX_EXECUTION_TIMEOUT` | Plugin-Daemon | 600 | Max seconds for one plugin call. |
| `PLUGIN_REMOTE_INSTALLING_HOST` | Plugin-Daemon | 0.0.0.0 | Bind address of the plugin debugging port (upstream value). Not exposed publicly. |
| `PLUGIN_REMOTE_INSTALLING_PORT` | Plugin-Daemon | 5003 | Plugin debugging port. Add a TCP proxy to port 5003 only if you debug plugins remotely. |

## Configuration

- **Start command:** `/usr/bin/tini -g -- /bin/bash -c '[ "$(stat -c %U /home/dify)" = dify ] || chown -R dify:dify /home/dify; exec setpriv --reuid=dify --regid=dify --init-groups shellctl serve --listen [::]:5004 --require-auth-token'`
- **Healthcheck:** `/healthz`
- **Volume:** `/home/dify`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/signin`
- **Start command:** `docker-entrypoint.sh postgres -c max_connections=200`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Start command:** `python -c "import os,socket; s=socket.socket(socket.AF_INET6, socket.SOCK_STREAM); s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1); s.setsockopt(socket.IPPROTO_IPV6, socket.IPV6_V6ONLY, 0); s.bind(('::', 5050)); os.set_inheritable(s.fileno(), True); os.execvp('uvicorn', ['uvicorn', 'dify_agent.server.app:app', '--fd', str(s.fileno())])"`
- **Healthcheck:** `/docs`
- **Start command:** `/bin/bash -c 'printf "%s\n" "$SQUID_CONF" > /etc/squid/squid.conf && exec /usr/local/bin/entrypoint.sh -f /etc/squid/squid.conf -NYC'`
- **Start command:** `sh -c 'printf "%s\n" "$CADDYFILE" > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/bash -c 'if [ -n "$ADMIN_EMAIL" ]; then ( u=http://localhost:5001/console/api; for i in $(seq 1 180); do s=$(curl -fsS $u/setup 2>/dev/null) && break; sleep 5; done; case "$s" in *not_started*) c=$(mktemp); if curl -fsS -c $c -b $c -H "Content-Type: application/json" -d "{\"password\":\"$INIT_PASSWORD\"}" $u/init >/dev/null && curl -fsS -c $c -b $c -H "Content-Type: application/json" -d "{\"email\":\"$ADMIN_EMAIL\",\"name\":\"Admin\",\"password\":\"$ADMIN_PASSWORD\"}" $u/setup >/dev/null; then echo "dify-seed: created admin account $ADMIN_EMAIL"; else echo "dify-seed: admin setup failed; finish setup at /install with INIT_PASSWORD"; fi; rm -f $c;; *finished*) echo "dify-seed: setup already finished, skipping";; esac ) & fi; exec /bin/bash /entrypoint.sh'`
- **Start command:** `/usr/bin/tini -g -- /bin/bash -c '[ "$(stat -c %U /app/storage)" = dify ] || chown -R dify:dify /app/storage; exec setpriv --reuid=dify --regid=dify --init-groups /bin/bash -c "/app/commandline migrate && exec /app/main"'`
- **Healthcheck:** `/health/check`
- **Volume:** `/app/storage`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/dify-quick-start)
