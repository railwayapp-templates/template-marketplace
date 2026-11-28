# Deploy Rakazo on Railway

Self-hosted Rakazo: AI teammates with memory, routines and a real computer.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rakazo-self-hosted)

## About

![Rakazo — AI teammates you actually own](https://raw.githubusercontent.com/elie222/rakazo/main/docs/readme-hero.png)

Rakazo is an open-source platform for persistent AI teammates, with **5,000+ GitHub stars**: bots that keep their own conversations, memory and routines, and operate a real computer (browser, terminal, files and desktop) to get work done. Hosted assistants like Lindy start at $49.99 per user per month — run Rakazo on Railway for ~$10–15/month plus the model and sandbox usage you choose, and own your bots and their data.

---

An agent platform needs more than a chat UI: an API with migrations, a background worker for routines, a database, shared secrets for auth and encrypted credentials, and somewhere safe for bots to run code and browsers. Rakazo runs bot computers on remote sandbox providers instead of nested Docker, which suits Railway.

On Railway, every service starts together, the web domain is wired into the API's auth and origin settings automatically, and `BETTER_AUTH_SECRET`, `ENCRYPTION_KEY` and `SCREEN_PROXY_SECRET` are generated and shared where needed.

**Bot computers need a sandbox provider key.** The template uses E2B by default (`SANDBOX_PROVIDER=e2b`): add `E2B_API_KEY`, or switch to Daytona or Box with their key, or set `none` for chat-only bots. Rakazo is also still in beta, and this template pins v0.2.0 while upstream moves quickly.

Typical cost: **~$10–15/month** on Railway, plus your model usage and sandbox time (E2B's default sandbox is about $0.17 per hour while running, with $100 of free credit to start). Lindy's Team plan is $49.99 per active user per month for 5,000 credits.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| worker | [monotykamary/railway-template-rakazo](https://github.com/monotykamary/railway-template-rakazo) | Database |
| api | [monotykamary/railway-template-rakazo](https://github.com/monotykamary/railway-template-rakazo) | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18@sha256:3b8bc16ccb823c9a293b09d20d4180049502ee2b243b5989d59e258450044e22` | Database |
| web | `ghcr.io/elie222/rakazo/app:v0.2.0@sha256:2cb2749a580ab228816b0d75af413b0ee43d250b7a7beb36ba8926e92e746037` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATA_DIR` | worker | /data | Folder on the volume where the worker keeps workspace state. |
| `NODE_ENV` | worker | production | Runtime environment for Rakazo; keep it as production. |
| `LOG_LEVEL` | worker | info | How much Rakazo writes to the logs (info). Use debug when troubleshooting. |
| `BOX_API_KEY` | worker | (secret) | Box computer-provider key, copied from the api service. |
| `E2B_API_KEY` | worker | (secret) | E2B computer-provider key, copied from the api service. |
| `DATABASE_URL` | worker | - | Postgres connection string from the Postgres service, filled in automatically over the private network. |
| `AGENT_RUNTIME` | worker | pi | Engine that runs the bots; pi is Rakazo's standard runtime. |
| `WAKEUP_DRIVER` | worker | graphile | How queued jobs are picked up; graphile uses the Postgres database as the queue. |
| `ENCRYPTION_KEY` | worker | - | Same encryption key as the api service, so the worker can read stored credentials. |
| `DAYTONA_API_KEY` | worker | (secret) | Daytona computer-provider key, copied from the api service. |
| `SANDBOX_PROVIDER` | worker | e2b | Service that gives each bot its own computer: e2b, daytona, box, or none. Needs that provider's key on the api service. |
| `BETTER_AUTH_SECRET` | worker | (secret) | Left empty on purpose; the worker doesn't handle sign-ins. |
| `SCREEN_PROXY_SECRET` | worker | (secret) | Left empty on purpose; the worker doesn't serve screen views. |
| `PORT` | api | 3100 | Port the Rakazo API listens on inside the project. Leave it at 3100. |
| `API_URL` | api | - | Public address the API is reached through: the web service's domain. |
| `API_HOST` | api | 0.0.0.0 | Network address Rakazo binds to; 0.0.0.0 accepts traffic from Railway's proxy and private network. |
| `DATA_DIR` | api | /data | Folder on the volume where bot workspace checkpoints are saved. |
| `NODE_ENV` | api | production | Runtime environment for Rakazo; keep it as production. |
| `SMTP_URL` | api | - | Optional: SMTP address like smtps://user:pass@host:465. Turns on password reset emails. |
| `LOG_LEVEL` | api | info | How much Rakazo writes to the logs (info). Use debug when troubleshooting. |
| `EMAIL_FROM` | api | - | Optional: address that outgoing email is sent from. |
| `WEB_ORIGIN` | api | - | Browser origin allowed to call the API: the web service's public address. |
| `BOX_API_KEY` | api | (secret) | Your Box API key, needed when SANDBOX_PROVIDER is box. |
| `E2B_API_KEY` | api | (secret) | Your E2B API key (from e2b.dev), needed when SANDBOX_PROVIDER is e2b. |
| `RAKAZO_HOST` | api | - | Public domain of the web service, without https://. |
| `DATABASE_URL` | api | - | Postgres connection string from the Postgres service, filled in automatically over the private network. |
| `AGENT_RUNTIME` | api | pi | Engine that runs the bots; keep pi unless you know you need another. |
| `WAKEUP_DRIVER` | api | graphile | How the API queues bot jobs; graphile stores the queue in Postgres. |
| `ENCRYPTION_KEY` | api | - | Generated key that encrypts stored provider keys and tokens. Never change it once in use. |
| `BETTER_AUTH_URL` | api | - | Address the sign-in system uses for redirects: the web service's public address. |
| `DAYTONA_API_KEY` | api | (secret) | Your Daytona API key (from daytona.io), needed when SANDBOX_PROVIDER is daytona. |
| `SIGNUPS_ENABLED` | api | true | Open sign-up. The first account created becomes the owner of this deployment. |
| `COMPOSIO_API_KEY` | api | (secret) | Optional: Composio key that unlocks the ready-made plugin catalog. |
| `SANDBOX_PROVIDER` | api | e2b | Where bots get their own computer: e2b, daytona, box, or none. Add the matching API key. |
| `SIGNUP_ALLOWLIST` | api | - | Optional: comma-separated emails or domains allowed to sign up. Set it before opening sign-up. |
| `BETTER_AUTH_SECRET` | api | (secret) | Generated key that signs login sessions. Keep it unchanged. |
| `OPENROUTER_API_KEY` | api | (secret) | Optional: OpenRouter key so bots can answer right away. Users can also add their own models. |
| `SCREEN_PROXY_SECRET` | api | (secret) | Generated secret shared with the web service to protect the live screen view. |
| `POSTGRES_DB` | Postgres | railway | Database name created on first boot. |
| `DATABASE_URL` | Postgres | - | Full connection string, private-network. Do not edit. |
| `POSTGRES_USER` | Postgres | (secret) | Database user created on first boot. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated for you. Do not edit. |
| `PORT` | web | 5173 | Port the Rakazo web app listens on; the Railway domain points here. Leave it at 5173. |
| `NODE_ENV` | web | production | Runtime environment for Rakazo; keep it as production. |
| `LOG_LEVEL` | web | info | - |
| `RAKAZO_HOST` | web | - | This service's public domain, used to build links. Change it for a custom domain. |
| `API_PROXY_TARGET` | web | - | Private address of the api service; the web server forwards /api and /rpc there. Leave as is. |
| `RAKAZO_IMAGE_TAG` | web | sha-01a210225ed1818c4f41c902c45d1b5143f8ee68 | Image version this template pins, for reference only. |
| `SCREEN_PROXY_SECRET` | web | (secret) | Same screen-view secret as the api service, referenced automatically. |

## Configuration

- **Start command:** `pnpm --filter @rakazo/worker start`
- **Volume:** `/data`
- **Start command:** `bash -lc "pnpm --filter @rakazo/db exec prisma migrate deploy && pnpm --filter @rakazo/api start"`
- **Healthcheck:** `/health`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `pnpm --filter @rakazo/web preview --host 0.0.0.0 --port 5173`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/rakazo-self-hosted)
