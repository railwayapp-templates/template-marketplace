# Deploy OpenWebUI on Railway

Self-host Open WebUI [Nov'26]— durable Postgres, scalable sessions

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openwebui-team-production)

## About

Open WebUI is the most popular self-hosted AI chat interface — a private, ChatGPT-style UI for OpenAI, Anthropic, and other models, with multi-user accounts, roles, and built-in RAG. This template deploys it production-grade: PostgreSQL for durable data that survives every redeploy, and Redis for shared session and WebSocket state so it scales cleanly across multiple instances. It's the setup for a team that depends on Open WebUI daily — where the default single-container SQLite build isn't enough — with authentication and persistence wired from the first deploy.

---

This is Open WebUI built for teams and production, and the Postgres and Redis wiring is exactly what the default deploy lacks — both handled here.

**PostgreSQL for durable data — not fragile SQLite.** By default Open WebUI stores everything in a single SQLite file, which is fine for one user but a liability for a team: it's a single point of failure, harder to back up, and strained by concurrent writes. This template wires `DATABASE_URL` to a managed PostgreSQL, so all chats, users, settings, and documents live in a real database that survives redeploys, backs up cleanly, and handles many users writing at once. This is the difference between a personal instance and one a team relies on.

**Redis scales sessions and WebSockets across instances.** A single Open WebUI container keeps session and live-chat (WebSocket) state in memory, so you can't run more than one — a second instance wouldn't share logins or streams. This template wires Redis for shared session, cache, and WebSocket state, so Open WebUI can run multiple replicas behind Railway's load balancing without users being logged out or losing streaming responses. It's what makes the deployment horizontally scalable.

**Authenticated and private from boot.** Set `WEBUI_SECRET_KEY` to a stable value, create the first admin account, and set `ENABLE_SIGNUP=false` so the workspace stays behind a login. Every conversation and document stays on your infrastructure, with role-based access for team members — no per-seat fees and no data sent to a vendor.

**Bring your own models, with built-in RAG.** Add `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, or point at any OpenAI-compatible endpoint, and those models appear in the interface, selectable per chat, with inference running on your provider. Open WebUI also includes document upload with retrieval-augmented generation, a tool runner, and model management, so your team queries internal documents from the same private UI — all backed by the durable Postgres store.

Typical cost: **~$10–15/month** on Railway for Open WebUI, PostgreSQL, and Redis — more than a single-container deploy, but the reliability and scaling are the point for team use. Open WebUI is free and open source.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Open WebUI | `ghcr.io/open-webui/open-webui` | Web service |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Open WebUI | 8080 | Port Open WebUI listens on inside the container; the Railway domain points here. Leave it at 8080. |
| `REDIS_URL` | Open WebUI | - | Redis address for the team's shared app state, from the Redis service. |
| `WEBUI_URL` | Open WebUI | - | Public HTTPS address of Open WebUI, built from the Railway domain. Change it if you add a custom domain. |
| `WEBUI_AUTH` | Open WebUI | true | Every team member must sign in. Keep it on. |
| `DATABASE_URL` | Open WebUI | - | Postgres connection string from the Postgres service, filled in automatically over the private network. |
| `DO_NOT_TRACK` | Open WebUI | true | Tells bundled libraries not to send tracking data. |
| `OPENAI_API_KEY` | Open WebUI | (secret) | Optional: one OpenAI-compatible key for the whole team. |
| `WEBUI_SECRET_KEY` | Open WebUI | (secret) | Generated key that signs everyone's login sessions. Keep it unchanged. |
| `WEBSOCKET_MANAGER` | Open WebUI | redis | Uses Redis to keep live updates in sync. |
| `DATABASE_POOL_SIZE` | Open WebUI | 10 | Number of Postgres connections held open. |
| `SCARF_NO_ANALYTICS` | Open WebUI | true | Stops Scarf install statistics. |
| `OPENAI_API_BASE_URL` | Open WebUI | https://api.openai.com/v1 | Endpoint for that key; switch it for Gemini or another OpenAI-style API. Anthropic needs a proxy. |
| `WEBSOCKET_REDIS_URL` | Open WebUI | - | Redis address that relays live chat updates between workers. |
| `ANONYMIZED_TELEMETRY` | Open WebUI | false | Stops anonymous usage reports. |
| `DATABASE_POOL_RECYCLE` | Open WebUI | 1800 | How long a database connection lives before it's renewed, in seconds. |
| `DATABASE_POOL_TIMEOUT` | Open WebUI | 30 | How long to wait for a free database connection, in seconds. |
| `ENABLE_WEBSOCKET_SUPPORT` | Open WebUI | true | Live streaming of replies over websockets. |
| `DATABASE_POOL_MAX_OVERFLOW` | Open WebUI | 5 | Extra database connections allowed at peak times. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/openwebui-team-production)
