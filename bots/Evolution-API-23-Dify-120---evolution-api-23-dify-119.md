# Deploy Evolution API 2.3 + Dify 1.20 on Railway

WhatsApp AI agents and RAG bots: Evolution API + Dify, no Meta approval

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-23-dify-119)

## About

Evolution API + Dify gives you WhatsApp AI agents and RAG chatbots. Dify is an open-source platform for LLM apps: chatflows, agents, knowledge bases and 100+ model providers in a visual editor. Evolution API connects a WhatsApp number by scanning a QR code, like WhatsApp Web, with no Meta Business approval. Each message to your number goes to a Dify app, and Dify's answer goes back to the chat.

Evolution API is a Node.js service that keeps WhatsApp sessions open and exposes them as a REST API with a web manager. Its Dify integration sends every incoming message to a Dify app's chat API, keeps one Dify conversation per WhatsApp chat, and sends the answer back. Self-hosted Dify is several services: the API, a Celery worker and scheduler, the web console, a code sandbox, a plugin daemon for model providers and tools, an outbound proxy, PostgreSQL, Redis, a vector store and file storage.

This template deploys the whole stack on Railway's private network. Evolution API calls Dify's API over a private address that is already filled in as a variable.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dify-ssrf-proxy | `ubuntu/squid:6.6-24.04_beta` | Worker |
| dify-beat | `langgenius/dify-api:1.20.0` | Worker |
| Dify Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Evolution API | `evoapicloud/evolution-api:v2.3.8` | Web service |
| dify-api | `langgenius/dify-api:1.20.0` | Worker |
| dify-sandbox | `langgenius/dify-sandbox:0.2.15` | Worker |
| Evolution Redis | `redis:8.12` | Database |
| dify-plugin-daemon | `langgenius/dify-plugin-daemon:0.6.15-local` | Database |
| Dify | `nginx:1.30.6-alpine` | Web service |
| Dify Vector | `pgvector/pgvector:0.8.7-pg16` | Database |
| Dify Redis | `redis:8.12` | Database |
| dify-worker | `langgenius/dify-api:1.20.0` | Worker |
| Evolution Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| dify-web | `langgenius/dify-web:1.20.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `SQUID_CONFIG` | dify-ssrf-proxy | - | Proxy rules: internet allowed, private network denied except Evolution API (edit to allow more) |
| `MODE` | dify-beat | beat | Celery beat (schedules) |
| `DB_HOST` | dify-beat | - | Dify Postgres private host (auto-configured) |
| `DB_PORT` | dify-beat | - | Dify Postgres port (auto-configured) |
| `DB_TYPE` | dify-beat | postgresql | Dify metadata database type |
| `REDIS_DB` | dify-beat | 0 | Redis database for cache and sessions |
| `FILES_URL` | dify-beat | - | Public base URL of file links (auto-configured) |
| `LOG_LEVEL` | dify-beat | INFO | Log level |
| `S3_REGION` | dify-beat | - | Bucket region (auto-configured) |
| `DEPLOY_ENV` | dify-beat | PRODUCTION | Deployment environment |
| `REDIS_HOST` | dify-beat | - | Dify Redis private host (auto-configured) |
| `REDIS_PORT` | dify-beat | - | Dify Redis port (auto-configured) |
| `SECRET_KEY` | dify-beat | (secret) | Shared with dify-api (auto-configured) |
| `APP_API_URL` | dify-beat | - | Public web app API URL (auto-configured) |
| `APP_WEB_URL` | dify-beat | - | Public web app URL (auto-configured) |
| `DB_DATABASE` | dify-beat | - | Dify Postgres database (auto-configured) |
| `DB_PASSWORD` | dify-beat | (secret) | Dify Postgres password (auto-configured) |
| `DB_USERNAME` | dify-beat | (secret) | Dify Postgres user (auto-configured) |
| `S3_ENDPOINT` | dify-beat | - | Bucket endpoint (auto-configured) |
| `TRIGGER_URL` | dify-beat | - | Public base URL of trigger webhooks (auto-configured) |
| `STORAGE_TYPE` | dify-beat | s3 | File storage: the Railway Bucket |
| `VECTOR_STORE` | dify-beat | pgvector | Vector database for knowledge bases |
| `PGVECTOR_HOST` | dify-beat | - | Dify Vector private host (auto-configured) |
| `PGVECTOR_PORT` | dify-beat | - | Dify Vector port (auto-configured) |
| `PGVECTOR_USER` | dify-beat | (secret) | Dify Vector user (auto-configured) |
| `S3_ACCESS_KEY` | dify-beat | - | Bucket access key (auto-configured) |
| `S3_SECRET_KEY` | dify-beat | (secret) | Bucket secret key (auto-configured) |
| `REDIS_PASSWORD` | dify-beat | (secret) | Dify Redis password (auto-configured) |
| `REDIS_USERNAME` | dify-beat | (secret) | Dify Redis user (auto-configured) |
| `S3_BUCKET_NAME` | dify-beat | - | Bucket name (auto-configured) |
| `CONSOLE_API_URL` | dify-beat | - | Public console API URL (the Dify gateway) (auto-configured) |
| `CONSOLE_WEB_URL` | dify-beat | - | Public console URL (auto-configured) |
| `SERVICE_API_URL` | dify-beat | - | Public service API base shown in Dify (auto-configured) |
| `S3_ADDRESS_STYLE` | dify-beat | virtual | Railway Buckets use virtual-hosted-style URLs |
| `CELERY_BROKER_URL` | dify-beat | - | Celery broker (Redis database 1) (auto-configured) |
| `DISABLE_TELEMETRY` | dify-beat | true | Don't send anonymous community telemetry to otel.dify.ai |
| `MIGRATION_ENABLED` | dify-beat | false | Migrations run on dify-api only |
| `PGVECTOR_DATABASE` | dify-beat | - | Dify Vector database (auto-configured) |
| `PGVECTOR_PASSWORD` | dify-beat | (secret) | Dify Vector password (auto-configured) |
| `PLUGIN_DAEMON_KEY` | dify-beat | - | dify-plugin-daemon key (auto-configured) |
| `PLUGIN_DAEMON_URL` | dify-beat | - | dify-plugin-daemon URL (auto-configured) |
| `INTERNAL_FILES_URL` | dify-beat | - | Private file URL for the plugin daemon and sandbox (auto-configured) |
| `MARKETPLACE_API_URL` | dify-beat | https://marketplace.dify.ai | Dify Marketplace API |
| `MARKETPLACE_ENABLED` | dify-beat | true | Install model providers and tools from the Dify Marketplace |
| `SSRF_PROXY_HTTP_URL` | dify-beat | - | Outbound proxy for HTTP nodes and tools (auto-configured) |
| `SSRF_PROXY_HTTPS_URL` | dify-beat | - | Outbound proxy for HTTPS (auto-configured) |
| `ENDPOINT_URL_TEMPLATE` | dify-beat | - | Public URL of plugin endpoints (auto-configured) |
| `CODE_EXECUTION_API_KEY` | dify-beat | (secret) | dify-sandbox key (auto-configured) |
| `S3_USE_AWS_MANAGED_IAM` | dify-beat | false | Use the bucket keys, not an AWS role |
| `CODE_EXECUTION_ENDPOINT` | dify-beat | - | dify-sandbox URL (auto-configured) |
| `INNER_API_KEY_FOR_PLUGIN` | dify-beat | (secret) | Key the plugin daemon uses to call back (auto-configured) |
| `POSTGRES_DB` | Dify Postgres | railway | Database name |
| `DATABASE_URL` | Dify Postgres | - | Private connection URL |
| `POSTGRES_USER` | Dify Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Dify Postgres | (secret) | Postgres password (generated) |
| `TZ` | Evolution API | UTC | Time zone (the image defaults to America/Sao_Paulo) |
| `PORT` | Evolution API | 8080 | Port Evolution API listens on |
| `LANGUAGE` | Evolution API | en | Manager and message language |
| `LOG_LEVEL` | Evolution API | ERROR,WARN,INFO,LOG,WEBHOOKS | Log levels to print |
| `SERVER_URL` | Evolution API | - | Public URL of this service, used in webhooks and media links |
| `CORS_ORIGIN` | Evolution API | * | Allowed browser origins |
| `LOG_BAILEYS` | Evolution API | error | WhatsApp library log level |
| `SERVER_PORT` | Evolution API | - | Same as PORT |
| `SERVER_TYPE` | Evolution API | http | Plain HTTP inside Railway; Railway terminates TLS |
| `DEL_INSTANCE` | Evolution API | false | Minutes before a disconnected instance is deleted; false keeps it |
| `DIFY_ENABLED` | Evolution API | true | Turn on the Dify integration (Integrations > Dify in the manager, /dify/* in the API) |
| `CACHE_REDIS_URI` | Evolution API | - | Redis connection URL (private network) |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database type |
| `TELEMETRY_ENABLED` | Evolution API | false | Send usage telemetry to the Evolution API project |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | In-memory cache (off; Redis is used) |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Use Redis for cache |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Global API key (generated). Send it as the apikey header and use it to log in to the manager at /manager |
| `CACHE_REDIS_PREFIX_KEY` | Evolution API | evolution | Prefix for Redis keys |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Postgres connection URL (private network) |
| `DATABASE_SAVE_DATA_CHATS` | Evolution API | true | Store chats |
| `DATABASE_SAVE_DATA_LABELS` | Evolution API | true | Store labels |
| `CACHE_REDIS_SAVE_INSTANCES` | Evolution API | false | Keep WhatsApp sessions in Postgres, not Redis |
| `DATABASE_SAVE_DATA_CONTACTS` | Evolution API | true | Store contacts |
| `DATABASE_SAVE_DATA_HISTORIC` | Evolution API | true | Store history synced from the phone |
| `DATABASE_SAVE_DATA_INSTANCE` | Evolution API | true | Store instances in Postgres |
| `DATABASE_SAVE_MESSAGE_UPDATE` | Evolution API | true | Store message status updates |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | Evolution API | true | Store new messages |
| `DATABASE_CONNECTION_CLIENT_NAME` | Evolution API | evolution | Name of this installation in the database |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | Evolution API | true | Show instances in fetchInstances |
| `MODE` | dify-api | api | Run the API server |
| `PORT` | dify-api | 5001 | API port |
| `DB_HOST` | dify-api | - | Dify Postgres private host (auto-configured) |
| `DB_PORT` | dify-api | - | Dify Postgres port (auto-configured) |
| `DB_TYPE` | dify-api | postgresql | Dify metadata database type |
| `REDIS_DB` | dify-api | 0 | Redis database for cache and sessions |
| `DIFY_PORT` | dify-api | 5001 | API port |
| `FILES_URL` | dify-api | - | Public base URL of file links (auto-configured) |
| `LOG_LEVEL` | dify-api | INFO | Log level |
| `S3_REGION` | dify-api | - | Bucket region (auto-configured) |
| `ADMIN_NAME` | dify-api | Admin | Display name of the admin account |
| `DEPLOY_ENV` | dify-api | PRODUCTION | Deployment environment |
| `REDIS_HOST` | dify-api | - | Dify Redis private host (auto-configured) |
| `REDIS_PORT` | dify-api | - | Dify Redis port (auto-configured) |
| `SECRET_KEY` | dify-api | (secret) | Signs sessions and encrypts stored secrets; shared with worker and beat. Never change it after the first deploy |
| `ADMIN_EMAIL` | dify-api | - | Admin email from the Dify service (auto-configured) |
| `APP_API_URL` | dify-api | - | Public web app API URL (auto-configured) |
| `APP_WEB_URL` | dify-api | - | Public web app URL (auto-configured) |
| `DB_DATABASE` | dify-api | - | Dify Postgres database (auto-configured) |
| `DB_PASSWORD` | dify-api | (secret) | Dify Postgres password (auto-configured) |
| `DB_USERNAME` | dify-api | (secret) | Dify Postgres user (auto-configured) |
| `S3_ENDPOINT` | dify-api | - | Bucket endpoint (auto-configured) |
| `TRIGGER_URL` | dify-api | - | Public base URL of trigger webhooks (auto-configured) |
| `STORAGE_TYPE` | dify-api | s3 | File storage: the Railway Bucket |
| `VECTOR_STORE` | dify-api | pgvector | Vector database for knowledge bases |
| `DIFY_SETUP_PY` | dify-api | import json, os, sys, time, urllib.error, urllib.request

def call(host, method, path, body=None, cookie=None):
    h = {"Content-Type": "application/json"}
    if cookie:
        h["Cookie"] = cookie
    data = json.dumps(body).encode() if body is not None else None
    req = urllib.request.Request("http://%s:5001/console/api%s" % (host, path), data=data, headers=h, method=method)
    try:
        with urllib.request.urlopen(req, timeout=30) as r:
            return r.status, r.read().decode(), r.headers.get_all("Set-Cookie") or []
    except urllib.error.HTTPError as e:
        return e.code, e.read().decode(), e.headers.get_all("Set-Cookie") or []
    except Exception as e:
        return 0, repr(e), []

def log(msg):
    print("[dify-setup] " + msg, flush=True)

email, password = os.environ.get("ADMIN_EMAIL", "").strip(), os.environ.get("ADMIN_PASSWORD", "")
name = (os.environ.get("ADMIN_NAME") or "Admin")[:30]
if not email or not password:
    log("ADMIN_EMAIL or ADMIN_PASSWORD is empty: open the Dify URL and finish /install with INIT_PASSWORD")
    sys.exit(0)
host, status, text = None, 0, ""
end = time.time() + 1800
while time.time() < end and host is None:
    for h in ("127.0.0.1", "[::1]"):
        status, text, _ = call(h, "GET", "/setup")
        if status == 200:
            host = h
            break
    else:
        time.sleep(5)
if host is None:
    log("API did not answer within 30 minutes (%s %s)" % (status, text[:200]))
    sys.exit(1)
if json.loads(text).get("step") == "finished":
    log("setup already done; the admin account is managed in Dify (Settings > Account)")
    sys.exit(0)
cookie = None
if os.environ.get("INIT_PASSWORD"):
    status, text, cookies = call(host, "POST", "/init", {"password": os.environ["INIT_PASSWORD"]})
    if status not in (200, 201):
        log("init password check failed: %s %s" % (status, text[:200]))
        sys.exit(1)
    cookie = "; ".join(c.split(";", 1)[0] for c in cookies)
status, text, _ = call(host, "POST", "/setup", {"email": email, "name": name, "password": password}, cookie)
if status in (200, 201):
    log("admin account %s created" % email)
else:
    log("setup failed: %s %s (finish /install by hand with INIT_PASSWORD)" % (status, text[:300]))
    sys.exit(1)
 | Start-up script that creates the admin account once (do not change) |
| `INIT_PASSWORD` | dify-api | (secret) | Guards the /install page so nobody else can create the admin (generated, max 30 characters) |
| `PGVECTOR_HOST` | dify-api | - | Dify Vector private host (auto-configured) |
| `PGVECTOR_PORT` | dify-api | - | Dify Vector port (auto-configured) |
| `PGVECTOR_USER` | dify-api | (secret) | Dify Vector user (auto-configured) |
| `S3_ACCESS_KEY` | dify-api | - | Bucket access key (auto-configured) |
| `S3_SECRET_KEY` | dify-api | (secret) | Bucket secret key (auto-configured) |
| `ADMIN_PASSWORD` | dify-api | (secret) | Initial admin password from the Dify service (auto-configured) |
| `REDIS_PASSWORD` | dify-api | (secret) | Dify Redis password (auto-configured) |
| `REDIS_USERNAME` | dify-api | (secret) | Dify Redis user (auto-configured) |
| `S3_BUCKET_NAME` | dify-api | - | Bucket name (auto-configured) |
| `CONSOLE_API_URL` | dify-api | - | Public console API URL (the Dify gateway) (auto-configured) |
| `CONSOLE_WEB_URL` | dify-api | - | Public console URL (auto-configured) |
| `SERVICE_API_URL` | dify-api | - | Public service API base shown in Dify (auto-configured) |
| `S3_ADDRESS_STYLE` | dify-api | virtual | Railway Buckets use virtual-hosted-style URLs |
| `CELERY_BROKER_URL` | dify-api | - | Celery broker (Redis database 1) (auto-configured) |
| `DIFY_BIND_ADDRESS` | dify-api | [::] | Listen on IPv4 and IPv6 (Railway private network) |
| `DISABLE_TELEMETRY` | dify-api | true | Don't send anonymous community telemetry to otel.dify.ai |
| `MIGRATION_ENABLED` | dify-api | true | Run database migrations on start (only on dify-api) |
| `PGVECTOR_DATABASE` | dify-api | - | Dify Vector database (auto-configured) |
| `PGVECTOR_PASSWORD` | dify-api | (secret) | Dify Vector password (auto-configured) |
| `PLUGIN_DAEMON_KEY` | dify-api | - | dify-plugin-daemon key (auto-configured) |
| `PLUGIN_DAEMON_URL` | dify-api | - | dify-plugin-daemon URL (auto-configured) |
| `INTERNAL_FILES_URL` | dify-api | - | Private file URL for the plugin daemon and sandbox (auto-configured) |
| `MARKETPLACE_API_URL` | dify-api | https://marketplace.dify.ai | Dify Marketplace API |
| `MARKETPLACE_ENABLED` | dify-api | true | Install model providers and tools from the Dify Marketplace |
| `SSRF_PROXY_HTTP_URL` | dify-api | - | Outbound proxy for HTTP nodes and tools (auto-configured) |
| `SSRF_PROXY_HTTPS_URL` | dify-api | - | Outbound proxy for HTTPS (auto-configured) |
| `ENDPOINT_URL_TEMPLATE` | dify-api | - | Public URL of plugin endpoints (auto-configured) |
| `CODE_EXECUTION_API_KEY` | dify-api | (secret) | dify-sandbox key (auto-configured) |
| `S3_USE_AWS_MANAGED_IAM` | dify-api | false | Use the bucket keys, not an AWS role |
| `CODE_EXECUTION_ENDPOINT` | dify-api | - | dify-sandbox URL (auto-configured) |
| `INNER_API_KEY_FOR_PLUGIN` | dify-api | (secret) | Key the plugin daemon uses to call back (auto-configured) |
| `CONSOLE_CORS_ALLOW_ORIGINS` | dify-api | - | Origins allowed to call the console API (auto-configured) |
| `WEB_API_CORS_ALLOW_ORIGINS` | dify-api | * | Origins allowed to call published web apps (embedding) |
| `RESPECT_XFORWARD_HEADERS_ENABLED` | dify-api | true | Trust the gateway's X-Forwarded headers |
| `PORT` | dify-sandbox | 8194 | Sandbox port |
| `API_KEY` | dify-sandbox | (secret) | Key dify-api uses to run code (generated) |
| `GIN_MODE` | dify-sandbox | release | Server mode |
| `HTTP_PROXY` | dify-sandbox | - | Outbound proxy (auto-configured) |
| `HTTPS_PROXY` | dify-sandbox | - | Outbound proxy (auto-configured) |
| `SANDBOX_PORT` | dify-sandbox | 8194 | Sandbox port |
| `ENABLE_NETWORK` | dify-sandbox | true | Allow Code nodes to reach the internet through dify-ssrf-proxy |
| `WORKER_TIMEOUT` | dify-sandbox | 15 | Seconds a Code node may run |
| `REDISHOST` | Evolution Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Evolution Redis | 6379 | Redis port |
| `REDISUSER` | Evolution Redis | default | Redis user |
| `REDIS_URL` | Evolution Redis | - | Private connection URL |
| `REDISPASSWORD` | Evolution Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Evolution Redis | (secret) | Redis password (generated) |
| `DB_HOST` | dify-plugin-daemon | - | Dify Postgres private host (auto-configured) |
| `DB_PORT` | dify-plugin-daemon | - | Dify Postgres port (auto-configured) |
| `DB_TYPE` | dify-plugin-daemon | postgresql | Database type |
| `GIN_MODE` | dify-plugin-daemon | release | Server mode |
| `PLATFORM` | dify-plugin-daemon | local | Run plugins as local processes |
| `REDIS_HOST` | dify-plugin-daemon | - | Dify Redis private host (auto-configured) |
| `REDIS_PORT` | dify-plugin-daemon | - | Dify Redis port (auto-configured) |
| `SERVER_KEY` | dify-plugin-daemon | - | Key dify-api uses to call the plugin daemon (generated) |
| `DB_DATABASE` | dify-plugin-daemon | dify_plugin | Plugin database (created on first start) |
| `DB_PASSWORD` | dify-plugin-daemon | (secret) | Dify Postgres password (auto-configured) |
| `DB_SSL_MODE` | dify-plugin-daemon | disable | Plain connection on the private network |
| `DB_USERNAME` | dify-plugin-daemon | (secret) | Dify Postgres user (auto-configured) |
| `SERVER_PORT` | dify-plugin-daemon | 5002 | Plugin daemon port |
| `PPROF_ENABLED` | dify-plugin-daemon | false | Profiler off |
| `REDIS_PASSWORD` | dify-plugin-daemon | (secret) | Dify Redis password (auto-configured) |
| `DIFY_INNER_API_KEY` | dify-plugin-daemon | (secret) | Key the plugin daemon uses to call dify-api (generated) |
| `DIFY_INNER_API_URL` | dify-plugin-daemon | - | Private dify-api URL (auto-configured) |
| `PLUGIN_STORAGE_TYPE` | dify-plugin-daemon | local | Plugin packages live on this service's volume |
| `PLUGIN_WORKING_PATH` | dify-plugin-daemon | /app/storage/cwd | Installed plugin runtimes |
| `PLUGIN_INSTALLED_PATH` | dify-plugin-daemon | plugin | Installed plugin packages (under the storage root) |
| `MAX_PLUGIN_PACKAGE_SIZE` | dify-plugin-daemon | 52428800 | Largest plugin package in bytes |
| `PLUGIN_MEDIA_CACHE_PATH` | dify-plugin-daemon | assets | Media cache (under the storage root) |
| `PYTHON_ENV_INIT_TIMEOUT` | dify-plugin-daemon | 300 | Seconds a plugin may take to install its Python dependencies |
| `FORCE_VERIFYING_SIGNATURE` | dify-plugin-daemon | true | Only install signed plugins |
| `PLUGIN_PACKAGE_CACHE_PATH` | dify-plugin-daemon | plugin_packages | Package cache (under the storage root) |
| `PLUGIN_STORAGE_LOCAL_ROOT` | dify-plugin-daemon | /app/storage | Volume path |
| `PLUGIN_REMOTE_INSTALLING_ENABLED` | dify-plugin-daemon | false | Remote plugin debugging off (it would need a public TCP port) |
| `PORT` | Dify | 8080 | Gateway port |
| `ADMIN_EMAIL` | Dify | admin@example.com | Email of the Dify admin account, created at deploy time. You log in with it; change it to your own before deploying |
| `NGINX_CONFIG` | Dify | - | Gateway routes: console, API, files, plugin hooks to dify-api / dify-plugin-daemon, the rest to dify-web (do not change) |
| `ADMIN_PASSWORD` | Dify | (secret) | Initial admin password (generated). Read it here after deploy. Used once at first start; later changes happen in Dify (Settings > Account), not here |
| `GATEWAY_START_SH` | Dify | set -eu
resolver=$(awk '/^nameserver/ {print $2; exit}' /etc/resolv.conf)
case "$resolver" in *:*) resolver="[$resolver]";; esac
printf 'resolver %s valid=10s;\n' "$resolver" > /etc/nginx/conf.d/default.conf
printf '%s\n' "$NGINX_CONFIG" >> /etc/nginx/conf.d/default.conf
exec nginx -g 'daemon off;'
 | Gateway start script: sets the private DNS resolver and starts nginx (do not change) |
| `DIFY_PUBLIC_API_URL` | Dify | - | Public Dify service API URL, for clients outside Railway (auto-configured) |
| `DIFY_PRIVATE_API_URL` | Dify | - | Private Dify API URL. Paste it as API URL in Evolution's Dify integration (auto-configured) |
| `POSTGRES_DB` | Dify Vector | railway | Database name |
| `DATABASE_URL` | Dify Vector | - | Private connection URL |
| `POSTGRES_USER` | Dify Vector | (secret) | Database user (superuser; Dify runs CREATE EXTENSION vector) |
| `POSTGRES_PASSWORD` | Dify Vector | (secret) | Postgres password (generated) |
| `REDISHOST` | Dify Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Dify Redis | 6379 | Redis port |
| `REDISUSER` | Dify Redis | default | Redis user |
| `REDIS_URL` | Dify Redis | - | Private connection URL |
| `REDISPASSWORD` | Dify Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Dify Redis | (secret) | Redis password (generated) |
| `MODE` | dify-worker | worker | Celery worker (queues) |
| `DB_HOST` | dify-worker | - | Dify Postgres private host (auto-configured) |
| `DB_PORT` | dify-worker | - | Dify Postgres port (auto-configured) |
| `DB_TYPE` | dify-worker | postgresql | Dify metadata database type |
| `REDIS_DB` | dify-worker | 0 | Redis database for cache and sessions |
| `FILES_URL` | dify-worker | - | Public base URL of file links (auto-configured) |
| `LOG_LEVEL` | dify-worker | INFO | Log level |
| `S3_REGION` | dify-worker | - | Bucket region (auto-configured) |
| `DEPLOY_ENV` | dify-worker | PRODUCTION | Deployment environment |
| `REDIS_HOST` | dify-worker | - | Dify Redis private host (auto-configured) |
| `REDIS_PORT` | dify-worker | - | Dify Redis port (auto-configured) |
| `SECRET_KEY` | dify-worker | (secret) | Shared with dify-api (auto-configured) |
| `APP_API_URL` | dify-worker | - | Public web app API URL (auto-configured) |
| `APP_WEB_URL` | dify-worker | - | Public web app URL (auto-configured) |
| `DB_DATABASE` | dify-worker | - | Dify Postgres database (auto-configured) |
| `DB_PASSWORD` | dify-worker | (secret) | Dify Postgres password (auto-configured) |
| `DB_USERNAME` | dify-worker | (secret) | Dify Postgres user (auto-configured) |
| `S3_ENDPOINT` | dify-worker | - | Bucket endpoint (auto-configured) |
| `TRIGGER_URL` | dify-worker | - | Public base URL of trigger webhooks (auto-configured) |
| `STORAGE_TYPE` | dify-worker | s3 | File storage: the Railway Bucket |
| `VECTOR_STORE` | dify-worker | pgvector | Vector database for knowledge bases |
| `PGVECTOR_HOST` | dify-worker | - | Dify Vector private host (auto-configured) |
| `PGVECTOR_PORT` | dify-worker | - | Dify Vector port (auto-configured) |
| `PGVECTOR_USER` | dify-worker | (secret) | Dify Vector user (auto-configured) |
| `S3_ACCESS_KEY` | dify-worker | - | Bucket access key (auto-configured) |
| `S3_SECRET_KEY` | dify-worker | (secret) | Bucket secret key (auto-configured) |
| `REDIS_PASSWORD` | dify-worker | (secret) | Dify Redis password (auto-configured) |
| `REDIS_USERNAME` | dify-worker | (secret) | Dify Redis user (auto-configured) |
| `S3_BUCKET_NAME` | dify-worker | - | Bucket name (auto-configured) |
| `CONSOLE_API_URL` | dify-worker | - | Public console API URL (the Dify gateway) (auto-configured) |
| `CONSOLE_WEB_URL` | dify-worker | - | Public console URL (auto-configured) |
| `SERVICE_API_URL` | dify-worker | - | Public service API base shown in Dify (auto-configured) |
| `S3_ADDRESS_STYLE` | dify-worker | virtual | Railway Buckets use virtual-hosted-style URLs |
| `CELERY_BROKER_URL` | dify-worker | - | Celery broker (Redis database 1) (auto-configured) |
| `DISABLE_TELEMETRY` | dify-worker | true | Don't send anonymous community telemetry to otel.dify.ai |
| `MIGRATION_ENABLED` | dify-worker | false | Migrations run on dify-api only |
| `PGVECTOR_DATABASE` | dify-worker | - | Dify Vector database (auto-configured) |
| `PGVECTOR_PASSWORD` | dify-worker | (secret) | Dify Vector password (auto-configured) |
| `PLUGIN_DAEMON_KEY` | dify-worker | - | dify-plugin-daemon key (auto-configured) |
| `PLUGIN_DAEMON_URL` | dify-worker | - | dify-plugin-daemon URL (auto-configured) |
| `INTERNAL_FILES_URL` | dify-worker | - | Private file URL for the plugin daemon and sandbox (auto-configured) |
| `MARKETPLACE_API_URL` | dify-worker | https://marketplace.dify.ai | Dify Marketplace API |
| `MARKETPLACE_ENABLED` | dify-worker | true | Install model providers and tools from the Dify Marketplace |
| `SSRF_PROXY_HTTP_URL` | dify-worker | - | Outbound proxy for HTTP nodes and tools (auto-configured) |
| `CELERY_WORKER_AMOUNT` | dify-worker | 4 | Concurrent Celery tasks (indexing, workflow storage, mail) |
| `SSRF_PROXY_HTTPS_URL` | dify-worker | - | Outbound proxy for HTTPS (auto-configured) |
| `ENDPOINT_URL_TEMPLATE` | dify-worker | - | Public URL of plugin endpoints (auto-configured) |
| `CODE_EXECUTION_API_KEY` | dify-worker | (secret) | dify-sandbox key (auto-configured) |
| `S3_USE_AWS_MANAGED_IAM` | dify-worker | false | Use the bucket keys, not an AWS role |
| `CODE_EXECUTION_ENDPOINT` | dify-worker | - | dify-sandbox URL (auto-configured) |
| `INNER_API_KEY_FOR_PLUGIN` | dify-worker | (secret) | Key the plugin daemon uses to call back (auto-configured) |
| `POSTGRES_DB` | Evolution Postgres | railway | Database name |
| `DATABASE_URL` | Evolution Postgres | - | Private connection URL |
| `POSTGRES_USER` | Evolution Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Evolution Postgres | (secret) | Postgres password (generated) |
| `PORT` | dify-web | 3000 | Web port |
| `HOSTNAME` | dify-web | :: | Listen on IPv4 and IPv6 (Railway private network) |
| `DEPLOY_ENV` | dify-web | PRODUCTION | Deployment environment |
| `APP_API_URL` | dify-web | - | Public web app API URL (auto-configured) |
| `CONSOLE_API_URL` | dify-web | - | Public console API URL (auto-configured) |
| `CONSOLE_WEB_URL` | dify-web | - | Public console URL (auto-configured) |
| `MARKETPLACE_URL` | dify-web | https://marketplace.dify.ai | Dify Marketplace |
| `MARKETPLACE_API_URL` | dify-web | https://marketplace.dify.ai | Dify Marketplace API |
| `SERVER_CONSOLE_API_URL` | dify-web | - | Private API URL for server-side calls (auto-configured) |
| `NEXT_TELEMETRY_DISABLED` | dify-web | 1 | Next.js telemetry off |
| `NEXT_PUBLIC_ENABLE_AGENT_V2` | dify-web | false | Agent V2 needs the agent backend and local sandbox, which this template does not include |

## Configuration

- **Start command:** `/bin/sh -c "printenv SQUID_CONFIG > /etc/squid/squid.conf && exec squid -N -f /etc/squid/squid.conf"`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/evolution/instances`
- **Start command:** `/bin/bash -c "printenv DIFY_SETUP_PY > /tmp/dify_setup.py && (python /tmp/dify_setup.py &) && exec /bin/bash /entrypoint.sh"`
- **Healthcheck:** `/health`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/app/storage`
- **Start command:** `/bin/sh -c "printenv GATEWAY_START_SH > /tmp/start.sh && exec sh /tmp/start.sh"`
- **Healthcheck:** `/favicon.ico`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution-api-23-dify-119)
