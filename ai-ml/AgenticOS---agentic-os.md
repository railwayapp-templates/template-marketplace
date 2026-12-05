# Deploy AgenticOS on Railway

Self-hosted AI agents for teams: tools, knowledge bases, Slack, approvals

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentic-os)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentic-os)

[AgenticOS](https://github.com/vstorm-co/agenticos) is an open-source platform where a team builds and runs its AI agents together: agents with tools, knowledge bases and 4,700+ MCP servers, shared chat, routines that run on a schedule, approvals before risky actions, budgets, an audit trail, and connections to Slack, Mattermost, Telegram and more. It works with your own model keys (OpenAI, Anthropic, Google, OpenRouter and others) and is licensed Apache-2.0. This template runs AgenticOS 1.101.0 on Railway: the web app, the API, the background worker, Postgres with pgvector, Redis and a bucket for files, with your owner account ready on the first boot and sign-up closed to invitations.

This is a community template, not made or supported by the AgenticOS authors.

Before deploying, set `ADMIN_EMAIL` on the API service to your email. Optionally set `BOOTSTRAP_API_KEY` to a key for `BOOTSTRAP_PROVIDER` (`openai` by default; also `anthropic`, `google` or `openrouter`) so the demo agent answers straight away. Deploy and wait for the green checks: the first boot applies the database migrations and creates your account, which takes a few minutes. Then open the **AgenticOS** service's Railway domain and sign in with `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD` from the API service's Variables tab. Change the password under your profile afterwards; the variable is only used on the first boot.

**Plan:** AgenticOS needs the Hobby plan or higher. At rest the API uses about 0.85 GB (up to 1.6 GB while its first boot migrates) and the worker about 1.2 GB, more than the Free (0.5 GB) and Trial (1 GB) plans allow a service. On those plans every service shows a page saying so instead of being killed for memory over and over; upgrade the workspace and redeploy.

**Why sign-up is closed:** AgenticOS lets anyone register by default, and on a public address that would admit strangers. The template switches it to invite only on the first boot. Invite your team from the Organization page; to change the policy, open Admin > Deployment > Access & accounts. The sign-in page still shows a Register link, but it refuses anyone without an invitation.

**Model keys:** if you skipped `BOOTSTRAP_API_KEY`, add one under Connections > Vault, then choose the model for each agent in its Agent Builder (the Architect and the AgenticOS assistant both start without one). Keys and tokens you store are encrypted with `VAULT_MASTER_KEY`. Keep that variable: if it is lost or changed, every stored key has to be entered again.

**Your data:** users, agents, chats, knowledge bases and their embeddings are in the Postgres service, on its volume. Uploaded documents, chat attachments and generated images live in the Files bucket, which the API and the worker both use. Redis only holds rate limits and live updates. Redeploys keep everything, and the API applies AgenticOS's migrations on every start, so a new image upgrades the database by itself.

**Custom domains:** add one to the AgenticOS service and one to the API service. Then on the API set `FRONTEND_URL` and `PUBLIC_SITE_URL` to the web address, add it to `CORS_ORIGINS`, and set `PUBLIC_BASE_URL`, `PUBLIC_API_URL` and `PUBLIC_WS_URL` (`wss://`) to the API address; on the AgenticOS service set `PUBLIC_SITE_URL`, `PUBLIC_API_URL` and `PUBLIC_WS_URL` to match. Redeploy all three app services.

**Optional extras**, added to the API and Worker services any time:

- Email for invitations and notifications: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `EMAIL_FROM`
- Google, GitHub or OIDC sign-in: the variables in the [configuration reference](https://github.com/vstorm-co/agenticos/blob/main/docs/configuration.md), then list the providers in `OAUTH_PROVIDERS` on the AgenticOS service

**What is not included:** AgenticOS's code sandbox (`sandboxd`) and its private browser containers start throwaway Docker containers, which needs a Docker daemon that Railway does not give a service. Agents work without them; to give agents code execution, register a remote sandbox under Connections > Sandboxes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `valkey/valkey:8.1.12-alpine` | Database |
| AgenticOS | `ghcr.io/two-workspaces/agenticos-web:b0789f5` | Web service |
| Postgres | `pgvector/pgvector:0.8.7-pg16` | Database |
| Worker | `ghcr.io/two-workspaces/agenticos:b0789f5` | Worker |
| API | `ghcr.io/two-workspaces/agenticos:b0789f5` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password |
| `PORT` | AgenticOS | 3000 | Port of the web app; its Railway domain points here. Leave it at 3000. |
| `BACKEND_URL` | AgenticOS | - | The API over the private network. Leave as is. |
| `PUBLIC_WS_URL` | AgenticOS | - | The API's public address for live updates. |
| `PUBLIC_API_URL` | AgenticOS | - | The API's public address, which browsers call. Change it when you give the API a custom domain. |
| `OAUTH_PROVIDERS` | AgenticOS | none | Sign-in buttons to show: none, or a list such as google,github once you set those up on the API. |
| `PUBLIC_SITE_URL` | AgenticOS | - | This web app's address. Change it when you add a custom domain. |
| `POSTGRES_DB` | Postgres | agenticos | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |
| `DEBUG` | Worker | false | Leave as is. |
| `API_KEY` | Worker | (secret) | Same as on the API service. Leave as is. |
| `REDIS_HOST` | Worker | - | Redis over the private network: rate limits and live updates. Leave as is. |
| `REDIS_PORT` | Worker | 6379 | Leave as is. |
| `SECRET_KEY` | Worker | (secret) | Same as on the API service. Leave as is. |
| `ENVIRONMENT` | Worker | production | Runs AgenticOS with its production checks. Leave as is. |
| `POSTGRES_DB` | Worker | - | Leave as is. |
| `CORS_ORIGINS` | Worker | - | Same as on the API service. Leave as is. |
| `FRONTEND_URL` | Worker | - | Same as on the API service. Leave as is. |
| `POSTGRES_HOST` | Worker | - | Postgres over the private network. Leave as is. |
| `POSTGRES_PORT` | Worker | 5432 | Leave as is. |
| `POSTGRES_USER` | Worker | (secret) | Leave as is. |
| `PUBLIC_WS_URL` | Worker | - | Same as on the API service. Leave as is. |
| `PUBLIC_API_URL` | Worker | - | Same as on the API service. Leave as is. |
| `REDIS_PASSWORD` | Worker | (secret) | Leave as is. |
| `PUBLIC_BASE_URL` | Worker | - | Same as on the API service. Leave as is. |
| `PUBLIC_SITE_URL` | Worker | - | Same as on the API service. Leave as is. |
| `VAULT_MASTER_KEY` | Worker | - | Same as on the API service. Leave as is. |
| `AGENTICOS_SERVICE` | Worker | worker | Runs the background worker: agent runs, schedules, document ingestion and syncs. Leave as is. |
| `POSTGRES_PASSWORD` | Worker | (secret) | Leave as is. |
| `FILE_STORAGE_BACKEND` | Worker | s3 | Uploaded files go to the Files bucket, which the API and the worker both reach. Leave as is. |
| `FILE_STORAGE_S3_BUCKET` | Worker | - | Leave as is. |
| `FILE_STORAGE_S3_REGION` | Worker | - | Leave as is. |
| `WORKER_INGEST_CHILDREN` | Worker | 1 | Processes that parse and embed documents, about 0.4 GB each. Raise it for heavy knowledge-base use. |
| `FILE_STORAGE_S3_ENDPOINT` | Worker | - | Leave as is. |
| `FILE_STORAGE_S3_ACCESS_KEY` | Worker | - | Leave as is. |
| `FILE_STORAGE_S3_ENCRYPTION` | Worker | sse-s3 | Leave as is. |
| `FILE_STORAGE_S3_PATH_STYLE` | Worker | false | Railway buckets use virtual-hosted addresses. Leave as is. |
| `FILE_STORAGE_S3_SECRET_KEY` | Worker | (secret) | Leave as is. |
| `PORT` | API | 8000 | Port of the API; its Railway domain points here. Leave it at 8000. |
| `DEBUG` | API | false | Leave as is. |
| `API_KEY` | API | (secret) | Generated key for AgenticOS's shared programmatic access. |
| `ORG_NAME` | API | My Organization | Name of the first organization, used on the first boot. |
| `REDIS_HOST` | API | - | Redis over the private network: rate limits and live updates. Leave as is. |
| `REDIS_PORT` | API | 6379 | Leave as is. |
| `SECRET_KEY` | API | (secret) | Generated key that signs sign-in tokens. Changing it signs everyone out. |
| `ADMIN_EMAIL` | API | - | The email you sign in with. The owner account is created with it on the first boot. |
| `ENVIRONMENT` | API | production | Runs AgenticOS with its production checks. Leave as is. |
| `POSTGRES_DB` | API | - | Leave as is. |
| `CORS_ORIGINS` | API | - | Web addresses allowed to call the API, as a JSON list. Add your custom domain here. |
| `FRONTEND_URL` | API | - | Address of the web app, used in emails and redirects. Change it when you add a custom domain. |
| `POSTGRES_HOST` | API | - | Postgres over the private network. Leave as is. |
| `POSTGRES_PORT` | API | 5432 | Leave as is. |
| `POSTGRES_USER` | API | (secret) | Leave as is. |
| `PUBLIC_WS_URL` | API | - | This API's public address for live updates. |
| `ADMIN_PASSWORD` | API | (secret) | Generated password for the owner account; copy it from here to sign in. Only used on the first boot. |
| `PUBLIC_API_URL` | API | - | This API's public address. |
| `REDIS_PASSWORD` | API | (secret) | Leave as is. |
| `PUBLIC_BASE_URL` | API | - | This API's public address: Slack and Mattermost buttons and webhooks call it. |
| `PUBLIC_SITE_URL` | API | - | Address of the web app. Change it when you add a custom domain. |
| `UVICORN_WORKERS` | API | 1 | API processes. Each holds about 0.8 GB; one serves a team well. Raise it for a busy deployment. |
| `VAULT_MASTER_KEY` | API | - | Generated key that encrypts the API keys and tokens AgenticOS stores. Keep it: if it changes, they must be entered again. |
| `AGENTICOS_SERVICE` | API | api | Runs the AgenticOS API. Leave as is. |
| `BOOTSTRAP_API_KEY` | API | (secret) | Optional: an API key for BOOTSTRAP_PROVIDER, so the demo agent answers straight away. You can add keys later under Connections > Vault. |
| `POSTGRES_PASSWORD` | API | (secret) | Leave as is. |
| `BOOTSTRAP_PROVIDER` | API | openai | Model provider of the demo agent: openai, anthropic, google or openrouter. Used on the first boot. |
| `FILE_STORAGE_BACKEND` | API | s3 | Uploaded files go to the Files bucket, which the API and the worker both reach. Leave as is. |
| `FILE_STORAGE_S3_BUCKET` | API | - | Leave as is. |
| `FILE_STORAGE_S3_REGION` | API | - | Leave as is. |
| `FILE_STORAGE_S3_ENDPOINT` | API | - | Leave as is. |
| `FILE_STORAGE_S3_ACCESS_KEY` | API | - | Leave as is. |
| `FILE_STORAGE_S3_ENCRYPTION` | API | sse-s3 | Leave as is. |
| `FILE_STORAGE_S3_PATH_STYLE` | API | false | Railway buckets use virtual-hosted addresses. Leave as is. |
| `FILE_STORAGE_S3_SECRET_KEY` | API | (secret) | Leave as is. |
| `RATE_LIMIT_TRUST_FORWARDED_FOR` | API | true | Rate limits read the visitor's address from Railway's proxy. Leave as is. |

## Configuration

- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh valkey-server --requirepass $REDIS_PASSWORD --maxmemory 256mb --maxmemory-policy allkeys-lru --save '' --appendonly no"`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `docker-entrypoint.sh postgres -c max_connections=200`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v1/health`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agentic-os)
