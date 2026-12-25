# Deploy AgenticOS on Railway

AI agents for teams: tools, knowledge bases, routines, Slack and Mattermost

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agenticos)

## About

AgenticOS is an open source platform for building and running AI agents as a team: agents with tools and knowledge bases, chats, routines that run on a schedule, approvals, and connections to Slack, Mattermost, Telegram and more. This template runs a pinned stable AgenticOS release (1.132.0) with an owner account ready to sign in, sign-up locked to invitations, and your uploaded files kept safe across redeploys.

The template deploys four services:

- **AgenticOS**: the web app you open in your browser
- **API**: the AgenticOS server. It also runs the background worker (document ingestion, schedules, syncs) and applies database migrations on every start. Uploaded files live on its volume.
- **Postgres**: Railway's Postgres 16 with pgvector, which AgenticOS uses for knowledge bases
- **Redis**: a cache for rate limits and live updates

What it does for you:

- **You can sign in right away.** The owner account is created on first boot with your email and a generated password, and it is the platform admin.
- **Strangers cannot register.** AgenticOS allows open sign-up by default; this template switches it to invite only on first boot, so your public URL does not admit anyone. You invite your team from inside AgenticOS.
- **A working agent from minute one.** Paste a model API key at deploy time and the demo agent answers immediately. Skip it and add keys later under Settings.
- **Your files survive redeploys.** Chat attachments and documents are stored on a volume.
- **Chat buttons work.** Approve and Reject buttons in Slack or Mattermost call back to the API's public address, which is set for you.
- **Pinned stable release.** The app images use the same explicit stable AgenticOS tag (1.132.0, never a preview build), and the API applies database migrations on every start. This release is for fresh installs only: migration 0492 irreversibly drops departed member grants, so do not upgrade an existing deployment in place if those grants matter.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| API | `ghcr.io/vstorm-co/agenticos-backend:1.132.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16` | Database |
| Redis | `redis:8.12.2` | Database |
| AgenticOS | `ghcr.io/vstorm-co/agenticos-frontend:1.132.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | API | 8000 | Port the API listens on. |
| `DEBUG` | API | false | Debug mode. |
| `API_KEY` | API | (secret) | Key for AgenticOS's internal API. |
| `ORG_NAME` | API | My Organization | Name of the organization created on first boot. |
| `REDIS_HOST` | API | - | Redis host. |
| `SECRET_KEY` | API | (secret) | Signs sessions and tokens. |
| `ADMIN_EMAIL` | API | - | Email for the owner account created on first boot. You sign in with it. |
| `BOOT_SCRIPT` | API | # AgenticOS on Railway: migrations, a one-time first-boot setup, then the background
# worker and the API in one container. Upstream runs api and worker as two compose
# services sharing a media volume; a Railway volume attaches to one service only, so
# both run here. Railway restarts the container, not a process, hence the worker loop.
set -e
cd /app
echo "[boot] applying database migrations"
agenticos db upgrade

MARK=/app/media/.railway-bootstrapped
if [ ! -f "$MARK" ]; then
  # Owner account (made platform admin), organization, model profile and a demo agent.
  # Idempotent upstream, but run once so deleting the demo org later is not undone.
  echo "[boot] first boot: creating the owner $ADMIN_EMAIL and organization"
  agenticos cmd bootstrap --email "$ADMIN_EMAIL" --password "$ADMIN_PASSWORD" \
    --org "${ORG_NAME:-My Organization}" --provider "${BOOTSTRAP_PROVIDER:-anthropic}"
  # Sign-up is open by default upstream; on a public URL that admits anyone. Close it
  # to invitations, only when no sign-up setting was ever saved.
  python - <<'PY'
import asyncio
from app.db.session import get_db_context
from app.repositories import deployment_settings_repo

async def main():
    async with get_db_context() as db:
        if await deployment_settings_repo.get(db) is None:
            await deployment_settings_repo.upsert(db, update_data={"signup_mode": "invite_only"})
            print("[boot] sign-up set to invite only")

asyncio.run(main())
PY
  touch "$MARK"
fi

( while true; do
    python -m app.worker || true
    echo "[boot] worker stopped; restarting in 5s"
    sleep 5
  done ) &

echo "[boot] starting the API on :${PORT:-8000}"
# --host :: covers IPv6 (Railway's private network) and IPv4 (its health checker):
# with --workers uvicorn binds the socket itself and keeps the kernel's dual-stack default.
exec uvicorn app.main:app --host :: --port "${PORT:-8000}" \
  --workers "${UVICORN_WORKERS:-2}" --timeout-worker-healthcheck 60 --ws websockets-sansio
 | Start-up script (migrations, first-boot setup, worker, API). Kept in a variable because Railway runs start commands without a shell file. |
| `ENVIRONMENT` | API | production | Turns on AgenticOS's production checks. |
| `POSTGRES_DB` | API | - | Database name. |
| `CORS_ORIGINS` | API | - | Browser origins allowed to call the API. |
| `FRONTEND_URL` | API | - | The web app's address. |
| `POSTGRES_HOST` | API | - | Database host. |
| `POSTGRES_PORT` | API | 5432 | Database port. |
| `POSTGRES_USER` | API | (secret) | Database user. |
| `PUBLIC_WS_URL` | API | - | This API's websocket address. |
| `ADMIN_PASSWORD` | API | (secret) | Password for the owner account, generated. Read it here after deploying; change it in AgenticOS. |
| `PUBLIC_API_URL` | API | - | This API's public address. |
| `REDIS_PASSWORD` | API | (secret) | Redis password. |
| `PUBLIC_BASE_URL` | API | - | This API's public address; chat buttons (Slack, Mattermost) and OAuth callbacks come back here. |
| `PUBLIC_SITE_URL` | API | - | The web app's address. |
| `UVICORN_WORKERS` | API | 2 | API worker processes, about 450 MB each. Upstream suggests 2 for a team of ten. |
| `VAULT_MASTER_KEY` | API | - | Encrypts stored secrets (API keys, tokens). Keep it: losing it makes them unreadable. |
| `BOOTSTRAP_API_KEY` | API | (secret) | Optional API key for that provider, so the demo agent answers right away. You can add keys later under Settings. |
| `POSTGRES_PASSWORD` | API | (secret) | Database password. |
| `BOOTSTRAP_PROVIDER` | API | anthropic | Model provider for the demo agent: anthropic, openai, google or openrouter. |
| `WORKER_INGEST_CHILDREN` | API | 1 | Parallel document ingestions in the background worker. |
| `RATE_LIMIT_TRUST_FORWARDED_FOR` | API | true | Rate limits per visitor rather than per Railway proxy; safe because only Railway's proxy reaches this service. |
| `POSTGRES_DB` | Postgres | agenticos | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. |
| `PORT` | AgenticOS | 3000 | Port the web app listens on. |
| `HOSTNAME` | AgenticOS | :: | Listen on IPv6 and IPv4 (Railway's network uses both). |
| `NODE_ENV` | AgenticOS | production | Node environment. |
| `BACKEND_URL` | AgenticOS | - | The API over Railway's private network. |
| `PUBLIC_WS_URL` | AgenticOS | - | The API's websocket address, used by your browser. |
| `PUBLIC_API_URL` | AgenticOS | - | The API's public address, used by your browser. |
| `OAUTH_PROVIDERS` | AgenticOS | none | Sign-in buttons to show (google, github, ...). none until you configure an OAuth app. |
| `PUBLIC_SITE_URL` | AgenticOS | - | This web app's address. |

## Configuration

- **Start command:** `/bin/sh -c "printenv BOOT_SCRIPT > /tmp/boot.sh && exec sh /tmp/boot.sh"`
- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/media`
- **Start command:** `/usr/bin/tini -g -- /usr/local/bin/wrapper.sh postgres -p 5432 -c listen_addresses=* -c max_connections=200 -c max_parallel_workers_per_gather=0`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --maxmemory 384mb --maxmemory-policy allkeys-lru --save ''"`
- **Healthcheck:** `/api/health`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agenticos)
