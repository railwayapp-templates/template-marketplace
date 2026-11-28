# Deploy Synaplan on Railway

Open-source AI platform for your knowledge, models and chat channels

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/synaplan)

## About

[Synaplan](https://github.com/metadist/synaplan) is an open-source AI platform for your own knowledge, models and channels: chat with many model providers, upload documents for retrieval-augmented answers, and reach the same assistant from the web, a website widget, email or messengers. This template runs a private Synaplan with its database, cache and document parser.

This template deploys four services from published images:
- **Synaplan** (`ghcr.io/metadist/synaplan`): the web app and API on a public HTTPS domain, plus the background worker and scheduler in the same container, with a volume for uploaded files
- **MariaDB**: the database, including document search on MariaDB's vector type, on a volume
- **Redis**: queue, cache and locks, on a volume
- **Tika**: Apache Tika for text extraction from PDFs and office files, private only
It matches upstream's "lite" quickstart: spoken answers, Qdrant memories and live widget takeover are left out.
**After deploy:**
1. Open the Synaplan service's **Variables** tab and copy `BOOTSTRAP_ADMIN_PASSWORD`.
2. Open https://YOUR-RAILWAY-DOMAIN/login and sign in with `BOOTSTRAP_ADMIN_EMAIL` (default `admin@synaplan.local`) and that password.
3. Add at least one model key (`GROQ_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` or `GOOGLE_GEMINI_API_KEY`) to the service variables, or in the app. Synaplan's free Demo tier is switched on too, but its server may refuse requests from cloud hosts.
Self-sign-up and guest chat are off; invite users from the admin area.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:13.0.2` | Database |
| Tika | `apache/tika:3.3.3.0` | Worker |
| Synaplan | `ghcr.io/metadist/synaplan:5.8.9` | Web service |
| Redis | `redis:8.10-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_USER` | MariaDB | (secret) | Application database user. |
| `MARIADB_DATABASE` | MariaDB | synaplan | Database created on first start. |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Generated password of the application user. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Generated root password. |
| `PORT` | Synaplan | 80 | Port the web server listens on; the public domain targets it. |
| `APP_ENV` | Synaplan | prod | Symfony environment. |
| `APP_URL` | Synaplan | - | Public URL of Synaplan. Update it if you add a custom domain. |
| `DB_HOST` | Synaplan | - | MariaDB host on the private network. |
| `DB_NAME` | Synaplan | synaplan | Database name. |
| `DB_PORT` | Synaplan | 3306 | MariaDB port. |
| `DB_USER` | Synaplan | (secret) | Database user. |
| `LOCK_DSN` | Synaplan | - | Redis connection for locks. |
| `APP_DEBUG` | Synaplan | 0 | Debug output off. |
| `REDIS_DSN` | Synaplan | - | Redis connection for queue and cache. |
| `APP_SECRET` | Synaplan | (secret) | Generated Symfony application secret. |
| `LOG_FORMAT` | Synaplan | json | Log format. |
| `MAILER_DSN` | Synaplan | null://null | Symfony Mailer DSN for outgoing email; null://null sends nothing. Set an SMTP DSN to enable email. |
| `APP_VERSION` | Synaplan | 5.8.9 | Release shown in the app; keep in step with the image tag. |
| `DB_PASSWORD` | Synaplan | (secret) | Database password, from the MariaDB service. |
| `FRONTEND_URL` | Synaplan | - | Public URL of the web app, used in links and redirects. |
| `TOKEN_SECRET` | Synaplan | (secret) | Generated secret for signing tokens. |
| `FFMPEG_BINARY` | Synaplan | /usr/bin/ffmpeg | ffmpeg inside the image. |
| `TIKA_BASE_URL` | Synaplan | - | Apache Tika for text extraction. |
| `APP_SENDER_NAME` | Synaplan | Synaplan | Sender name on outgoing email. |
| `WHISPER_ENABLED` | Synaplan | false | Local speech-to-text off. |
| `FREEAPI_BASE_URL` | Synaplan | https://web.synaplan.com | Server of the free Demo tier. |
| `REALTIME_API_KEY` | Synaplan | (secret) | Generated key for the optional realtime service (not deployed here). |
| `REALTIME_ENABLED` | Synaplan | false | Live widget takeover (Centrifugo) is not deployed. |
| `DB_SERVER_VERSION` | Synaplan | mariadb-12.3.2 | Server version hint for Doctrine. |
| `SYNAPLAN_PLATFORM` | Synaplan | railway | Deployment hint shown in the admin area. |
| `GUEST_CHAT_ENABLED` | Synaplan | false | Anonymous guest chat off, so only signed-in users use your model keys. |
| `AI_DEFAULT_PROVIDER` | Synaplan | groq | Default model provider. |
| `AUTO_DOWNLOAD_MODELS` | Synaplan | false | Do not pull Ollama models on start. |
| `BOOTSTRAP_ADMIN_EMAIL` | Synaplan | admin@synaplan.local | Email of the first admin account, created on first start. Change it before deploying if you like. |
| `FRANKENPHP_WORKER_NUM` | Synaplan | 4 | PHP worker processes; raise for more traffic. |
| `REALTIME_TOKEN_SECRET` | Synaplan | (secret) | Generated secret for the optional realtime service (not deployed here). |
| `FEATURE_FREEAPI_ENABLED` | Synaplan | true | Offers Synaplan's free Demo tier in the chat (may refuse cloud hosts). |
| `SYNAPLAN_WEB_HEALTH_URL` | Synaplan | http://127.0.0.1/api/health | Health URL the worker and scheduler wait for, inside the same container. |
| `BOOTSTRAP_ADMIN_PASSWORD` | Synaplan | (secret) | Generated password of the first admin account. Copy it from here to sign in. |
| `FRANKENPHP_MAX_WAIT_TIME` | Synaplan | 15s | Max wait for a free PHP worker. |
| `REALTIME_ALLOWED_ORIGINS` | Synaplan | - | Allowed browser origin. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated password Synaplan uses for queue, cache and locks. |

## Configuration

- **Start command:** `docker-entrypoint.sh --max-allowed-packet=256M --innodb-buffer-pool-size=256M`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/sh -c 'exec java -cp "/tika-server-standard-${TIKA_VERSION}.jar:/tika-extras/*" org.apache.tika.server.core.TikaServerCli -h "[::]" -p 9998'`
- **Start command:** `/bin/bash -c 'export OLLAMA_BASE_URL="${OLLAMA_BASE_URL:-}" REALTIME_PUBLIC_WS_URL="${REALTIME_PUBLIC_WS_URL:-}"; H=/tmp/synaplan-helper; mkdir -p "$H"; cp -r /usr/local/bin/lib "$(command -v docker-entrypoint.sh)" "$H/"; sed -i -e "s/^prepare_role_cache() {/prepare_role_cache() { return 0;/" -e "s#php bin/console#php -d max_execution_time=0 bin/console#g" "$H/lib/container-runtime.sh"; run_role() { until php -r "exit(@file_get_contents(\"http://127.0.0.1/api/health\") === false ? 1 : 0);"; do sleep 5; done; while true; do SYNAPLAN_ROLE=$1 SYNAPLAN_WATCHDOG=0 PLUGINS_DIR=/nonexistent "$H/docker-entrypoint.sh" || true; echo "synaplan $1 role exited, restarting in 5s"; sleep 5; done; }; run_role worker & run_role scheduler & exec env SYNAPLAN_ROLE=web docker-entrypoint.sh'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/backend/var/uploads`
- **Start command:** `/bin/sh -c 'exec redis-server --appendonly yes --appendfsync everysec --maxmemory 256mb --maxmemory-policy allkeys-lru --requirepass "$REDIS_PASSWORD"'`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/synaplan)
