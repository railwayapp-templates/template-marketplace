# Deploy PandaProbe on Railway

Open source AI agent observability: traces, LLM evals and metrics

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pandaprobe)

## About

PandaProbe is an open source agent engineering platform. Your agents send traces through its SDKs (LangGraph, CrewAI, Claude Agent SDK, OpenAI, Anthropic, Gemini and more), and you debug them in a dashboard, score them with LLM-judged evaluations, and watch metrics over time. This template runs the full stack (AGPL-3.0, release v0.10.0) behind a password-protected gateway. No PandaProbe Cloud account and no external auth provider are needed.

PandaProbe needs PostgreSQL, Redis, a FastAPI backend, a Celery worker and scheduler, and a Next.js dashboard. This template wires all of it on Railway's private network:

- **Gateway**: Caddy, the only public service. It puts a login on the dashboard and the API, and lets your SDKs send traces with an API key.
- **Backend**: the PandaProbe API from upstream's image. It applies database migrations on every start.
- **Worker**: trace processing, evaluation runs and scheduled monitors (Celery worker with the beat scheduler built in).
- **Frontend**: the PandaProbe dashboard from upstream's image.
- **Postgres** and **Redis**: Railway's own images, with generated passwords.

Every password is generated per deploy. Only the Gateway gets a public domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Worker | `ghcr.io/chirpz-ai/pandaprobe-backend:v0.10.0` | Worker |
| Gateway | `caddy:2.10.2-alpine` | Web service |
| Redis | `redis:8.2` | Database |
| Backend | `ghcr.io/chirpz-ai/pandaprobe-backend:v0.10.0` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16` | Database |
| Frontend | `ghcr.io/chirpz-ai/pandaprobe-frontend:v0.10.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DEBUG` | Worker | - | Same as Backend. |
| `APP_ENV` | Worker | - | Same as Backend. |
| `APP_URL` | Worker | - | Same as Backend. |
| `REDIS_DB` | Worker | - | Same as Backend. |
| `LOG_LEVEL` | Worker | - | Same as Backend. |
| `REDIS_HOST` | Worker | - | Same as Backend. |
| `REDIS_PORT` | Worker | - | Same as Backend. |
| `POSTGRES_DB` | Worker | - | Same as Backend. |
| `AUTH_ENABLED` | Worker | - | Same as Backend. |
| `POSTGRES_HOST` | Worker | - | Same as Backend. |
| `POSTGRES_PORT` | Worker | - | Same as Backend. |
| `POSTGRES_USER` | Worker | (secret) | Same as Backend. |
| `EVAL_LLM_MODEL` | Worker | - | Same as Backend. |
| `GEMINI_API_KEY` | Worker | (secret) | Same as Backend. Set keys on Backend. |
| `OPENAI_API_KEY` | Worker | (secret) | Same as Backend. Set keys on Backend. |
| `ANTHROPIC_API_KEY` | Worker | (secret) | Same as Backend. Set keys on Backend. |
| `POSTGRES_PASSWORD` | Worker | (secret) | Same as Backend. |
| `EVAL_EMBEDDING_MODEL` | Worker | - | Same as Backend. |
| `PORT` | Gateway | 8080 | Gateway port. |
| `CADDYFILE` | Gateway | # PandaProbe gateway. The only public service.
#
# Upstream's public images run with AUTH_ENABLED=false (APP_ENV=development):
# every management route answers as a built-in superuser, and the dashboard
# has no login. This gateway is the lock on the door:
#   - dashboard and every /api route sit behind HTTP basic auth;
#   - SDK ingest routes (traces, sessions, evaluations) also pass with a
#     non-empty X-API-Key, which the backend validates against its key table;
#   - /api/health and the CLI code exchange are public.
# The backend ignores X-API-Key on management routes and falls back to the
# superuser, so an API key must never reach anything but the data plane.
{
	admin off
	auto_https off
	servers {
		trusted_proxies static private_ranges
	}
}

:{$PORT} {
	handle /healthz {
		respond "ok" 200
	}

	@public path /api/health /api/cli/auth/exchange
	handle @public {
		uri strip_prefix /api
		reverse_proxy {$BACKEND_HOST}
	}

	@sdk {
		path /api/traces /api/traces/* /api/sessions /api/sessions/* /api/evaluations /api/evaluations/*
		header_regexp X-API-Key ^\S+$
	}
	handle @sdk {
		# Collapse repeated headers into one value so the backend reads the same key we matched.
		request_header X-API-Key {http.request.header.X-API-Key}
		request_header -Authorization
		uri strip_prefix /api
		reverse_proxy {$BACKEND_HOST}
	}

	handle {
		basic_auth {
			{$DASHBOARD_USERNAME} {$DASHBOARD_PASSWORD_HASH}
		}
		handle_path /api/* {
			request_header -Authorization
			reverse_proxy {$BACKEND_HOST}
		}
		handle {
			reverse_proxy {$FRONTEND_HOST}
		}
	}
}
 | Gateway routing and auth rules. |
| `BACKEND_HOST` | Gateway | - | Private address of the API. |
| `FRONTEND_HOST` | Gateway | - | Private address of the dashboard. |
| `DASHBOARD_PASSWORD` | Gateway | (secret) | Dashboard login password. Change it here and redeploy the Gateway. |
| `DASHBOARD_USERNAME` | Gateway | (secret) | Dashboard login user. |
| `REDISHOST` | Redis | - | Private host. |
| `REDISPORT` | Redis | 6379 | Port. |
| `REDISUSER` | Redis | default | User. |
| `REDIS_URL` | Redis | - | Connection URL on the private network. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. |
| `PORT` | Backend | 8000 | API port. |
| `DEBUG` | Backend | false | Upstream debug mode. development turns it on unless set. |
| `APP_ENV` | Backend | development | Upstream runtime mode. Keep development: it is what allows the built-in single-user login behind the Gateway. |
| `APP_URL` | Backend | - | Public URL of this instance. |
| `REDIS_DB` | Backend | 0 | Redis database number. |
| `LOG_LEVEL` | Backend | INFO | Log level. |
| `REDIS_HOST` | Backend | - | Redis host with credentials. |
| `REDIS_PORT` | Backend | 6379 | Redis port. |
| `POSTGRES_DB` | Backend | - | Postgres database. |
| `AUTH_ENABLED` | Backend | false | Upstream identity-provider auth, off. The Gateway's basic auth protects the instance. |
| `POSTGRES_HOST` | Backend | - | Postgres host. |
| `POSTGRES_PORT` | Backend | 5432 | Postgres port. |
| `POSTGRES_USER` | Backend | (secret) | Postgres user. |
| `EVAL_LLM_MODEL` | Backend | openai/gpt-5.4-mini | Default judge model in LiteLLM provider/model form, e.g. anthropic/claude-haiku-4-5. A run can override it. |
| `GEMINI_API_KEY` | Backend | (secret) | Optional. Google AI Studio key for LLM-judged evaluations. |
| `OPENAI_API_KEY` | Backend | (secret) | Optional. OpenAI key for LLM-judged evaluations and embeddings. |
| `ALLOWED_ORIGINS` | Backend | - | CORS origins, JSON array. Add custom domains here. |
| `ANTHROPIC_API_KEY` | Backend | (secret) | Optional. Anthropic key for LLM-judged evaluations. |
| `POSTGRES_PASSWORD` | Backend | (secret) | Postgres password. |
| `EVAL_EMBEDDING_MODEL` | Backend | openai/text-embedding-3-small | Embedding model for similarity-based metrics, LiteLLM form. |
| `POSTGRES_DB` | Postgres | railway | Database PandaProbe uses. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password. |
| `PORT` | Frontend | 3000 | Dashboard port. |
| `HOSTNAME` | Frontend | :: | Listen on IPv6 and IPv4. |
| `PANDAPROBE_FRONTEND_BOOT` | Frontend | # PandaProbe frontend boot. Runs as the image user (nextjs), which owns /app/.next.
# Upstream's public image bakes NEXT_PUBLIC_API_URL=http://localhost:8000 at build
# time. Rewrite that one constant to the browser's own origin plus /api, which the
# Gateway routes to the backend. Same-origin means the browser reuses the basic-auth
# login, and custom domains work with no variable to update. Idempotent: a restart
# finds nothing left to replace.
cd /app
grep -rl 'http://localhost:8000' .next 2>/dev/null | while IFS= read -r f; do
  sed -i 's#"http://localhost:8000"#(typeof window!=="undefined"?window.location.origin+"/api":"")#g' "$f"
  echo "pandaprobe-boot: API URL rewritten in $f"
done
exec node server.js
 | Boot script: points the dashboard at /api on its own origin, then starts it. |

## Configuration

- **Start command:** `/app/.venv/bin/celery -A app.infrastructure.queue.celery_app worker -B --loglevel=info --concurrency=2`
- **Start command:** `/bin/sh -c "printenv CADDYFILE > /tmp/Caddyfile && DASHBOARD_PASSWORD_HASH=$(caddy hash-password --plaintext $DASHBOARD_PASSWORD) exec caddy run --config /tmp/Caddyfile --adapter caddyfile"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "/app/.venv/bin/python -m alembic upgrade head && exec /app/.venv/bin/uvicorn app.main:app --host '' --port 8000 --proxy-headers --forwarded-allow-ips '*'"`
- **Healthcheck:** `/health`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "printenv PANDAPROBE_FRONTEND_BOOT > /tmp/boot.sh && exec /bin/sh /tmp/boot.sh"`
- **Healthcheck:** `/`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/pandaprobe)
