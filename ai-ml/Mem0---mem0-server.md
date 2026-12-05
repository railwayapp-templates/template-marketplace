# Deploy Mem0 on Railway

Memory layer for AI agents: Mem0 REST API, dashboard and pgvector

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mem0-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/mem0-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=mem0)

[Mem0](https://github.com/mem0ai/mem0) is the open-source memory layer for AI agents and assistants. Your app sends it the messages of a conversation; Mem0 uses a language model to pull out the facts worth keeping ("is vegetarian", "prefers short answers", "works on the billing service"), stores them per user, agent or run, updates or drops old ones when new information contradicts them, and gives back the relevant memories for the next prompt through a vector search. It is licensed Apache-2.0. This template runs Mem0 2.2.1's self-hosted server on Railway: the REST API, the dashboard and Postgres with pgvector, with logins and API keys required from the first boot.

This is a community template, not made or supported by Mem0.

Before deploying, paste a model key into `OPENAI_API_KEY` on the **Mem0** service. An OpenAI key works as is (Mem0 uses `gpt-5-mini` and `text-embedding-3-small`). For OpenRouter, paste an OpenRouter key there and set `OPENAI_BASE_URL=https://openrouter.ai/api/v1`; the models then default to `openai/gpt-5-mini` and `openai/text-embedding-3-small`. `MEM0_DEFAULT_LLM_MODEL` and `MEM0_DEFAULT_EMBEDDER_MODEL` pick others.

Deploy and wait for the green checks. Then:

- **Dashboard:** open the **Dashboard** service's domain and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD` from the **Mem0** service's variables (the password is generated). There you browse and delete memories, see every user and agent that has memories, watch the request log, change the models, and create API keys.
- **API:** the **Mem0** service's domain. Send `X-API-Key: ‹key›` with each request: the generated `ADMIN_API_KEY` from the Mem0 service's variables, or a per-user key from the dashboard. Interactive docs are at `/docs`.

```bash
curl -X POST https://‹your-mem0-domain›/memories \
  -H "X-API-Key: ‹key›" -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"I am vegetarian and allergic to peanuts."}],"user_id":"alice"}'

curl -X POST https://‹your-mem0-domain›/search \
  -H "X-API-Key: ‹key›" -H "Content-Type: application/json" \
  -d '{"query":"what can alice eat?","filters":{"user_id":"alice"}}'
```

**Why the admin is created for you:** upstream's server lets whoever first opens the setup page (or calls `/auth/register`) become the admin. This template creates the admin from `ADMIN_EMAIL` and `ADMIN_PASSWORD` before the API opens, so registration is closed from the start. Change the password later in the dashboard's Settings. Lost it? Set `RESET_ADMIN_PASSWORD=true` on the Mem0 service, redeploy (the password goes back to `ADMIN_PASSWORD`), then delete the variable.

**Model costs:** every `POST /memories` makes one or two model calls (extracting facts, then deciding what to add, update or delete) plus embeddings; every search makes one embedding call. The defaults are small, cheap models; watch your provider's usage page in the first days.

**Your data:** memories (vectors) and the users, API keys and settings live in the Postgres service on its volume. The Mem0 service's own volume keeps the memory change history and the recent messages Mem0 reads when extracting new facts. Redeploys keep both.

**Telemetry:** upstream sends anonymous usage events by default. This template sets `MEM0_TELEMETRY=false`; set it to `true` to send them.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Dashboard | `ghcr.io/two-workspaces/mem0-dashboard:55201f7` | Web service |
| Mem0 | `ghcr.io/two-workspaces/mem0:55201f7` | Web service |
| Postgres | `pgvector/pgvector:0.8.7-pg17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Dashboard | 3000 | Port the dashboard listens on. |
| `DASHBOARD_URL` | Dashboard | - | This dashboard's own address (secure session cookie). |
| `API_INTERNAL_URL` | Dashboard | - | The API over the private network, for the dashboard's server side. |
| `NEXT_PUBLIC_API_URL` | Dashboard | - | The Mem0 API's public address; the browser calls it directly. |
| `NEXT_PUBLIC_INSTANCE_NAME` | Dashboard | Mem0 | Name shown in the dashboard. |
| `PORT` | Mem0 | 8000 | Port the API listens on; the Railway domain points here. |
| `JWT_SECRET` | Mem0 | (secret) | Signs dashboard sessions. Generated; changing it signs everyone out. |
| `ADMIN_EMAIL` | Mem0 | admin@example.com | Dashboard login email of the admin account created on first boot. |
| `APP_DB_NAME` | Mem0 | mem0_app | Second database for users, API keys and settings; created on first boot. |
| `POSTGRES_DB` | Mem0 | - | Database that holds the memories (vectors). |
| `ADMIN_API_KEY` | Mem0 | (secret) | Admin key for programmatic access: send it as the X-API-Key header. Generated. Per-user keys are made in the dashboard under API Keys. |
| `DASHBOARD_URL` | Mem0 | - | The dashboard's address, allowed to call this API from the browser (CORS). |
| `POSTGRES_HOST` | Mem0 | - | Postgres (with pgvector) over the private network; leave as is. |
| `POSTGRES_PORT` | Mem0 | 5432 | Postgres port. |
| `POSTGRES_USER` | Mem0 | (secret) | Database user. |
| `ADMIN_PASSWORD` | Mem0 | (secret) | Dashboard login password, generated. Used on first boot only; change it later in the dashboard's Settings, or set RESET_ADMIN_PASSWORD=true for one redeploy to put this value back. |
| `MEM0_TELEMETRY` | Mem0 | false | Anonymous usage events to Mem0's PostHog. Off; set true to send them. |
| `OPENAI_API_KEY` | Mem0 | (secret) | Required: an OpenAI key (Mem0 uses gpt-5-mini to extract memories and text-embedding-3-small to search them). An OpenRouter key works too with OPENAI_BASE_URL set below. |
| `HISTORY_DB_PATH` | Mem0 | /app/history/history.db | Memory change history and recent messages (SQLite) on this service's volume. |
| `OPENAI_BASE_URL` | Mem0 | - | Optional: an OpenAI-compatible endpoint for both chat and embeddings. For OpenRouter use https://openrouter.ai/api/v1 (models then default to openai/gpt-5-mini and openai/text-embedding-3-small). Leave empty for OpenAI. |
| `POSTGRES_PASSWORD` | Mem0 | (secret) | Database password. |
| `MEM0_DEFAULT_LLM_MODEL` | Mem0 | - | Optional: the model that extracts and updates memories. Empty uses gpt-5-mini. |
| `MEM0_DEFAULT_EMBEDDER_MODEL` | Mem0 | - | Optional: the embedding model. Empty uses text-embedding-3-small (1536 dimensions); a model with other dimensions needs a fresh collection. |
| `POSTGRES_DB` | Postgres | mem0 | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/auth/setup-status`
- **Volume:** `/app/history`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/mem0-server)
