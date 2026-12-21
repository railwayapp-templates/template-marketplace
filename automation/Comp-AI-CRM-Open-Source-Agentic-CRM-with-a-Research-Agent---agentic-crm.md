# Deploy Comp AI CRM | Open-Source Agentic CRM with a Research Agent on Railway

Comp AI's open-source CRM with Gmail sync and an AI research agent

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentic-crm)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/agentic-crm?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=agentic-crm)

[Comp AI CRM](https://github.com/trycompai/crm) is an open-source CRM built for AI agents. Sign in with Google or Microsoft and it builds your contacts, companies and deals from your own email and calendar. A research agent works its own queue in the background: it keeps a dossier on every account, books its own follow-ups and records what it could and couldn't check. This template runs release 1.16.0 as five Railway services and keeps upstream's own sign-in, encryption and cron jobs.

Upstream deploys to Vercel; this template runs the same code on Railway, built from the release tag:

- **CRM**: the Next.js app, the only public service. It proxies `/api/*` to the API on the private network, so your browser only ever talks to one domain, and Google's sign-in callback lands there too.
- **API**: NestJS with Better Auth, tRPC and the mailbox sync. It applies database migrations before it starts.
- **Agent**: the research agent on Vercel's eve framework, run with `eve start`. Its durable sessions live on a volume, and its bash tools use eve's built-in sandbox.
- **Cron**: every five minutes it runs the Gmail/Outlook sync, plus the daily jobs upstream schedules on Vercel (currency rates, tracking and archive retention, usage rollup).
- **Postgres**: everything else.

Secrets (session signing, the agent bridge, the cron token and the two encryption keys) are generated when you deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| CRM | `ghcr.io/two-workspaces/comp-crm:aa7688f` | Web service |
| Cron | `ghcr.io/two-workspaces/comp-crm:aa7688f` | Worker |
| Agent | `ghcr.io/two-workspaces/comp-crm:aa7688f` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| API | `ghcr.io/two-workspaces/comp-crm:aa7688f` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | CRM | 3000 | Port of the web app. Do not change. |
| `API_URL` | CRM | - | Public origin of the auth routes, which this app proxies to the API. Do not change. |
| `APP_URL` | CRM | - | Public address of the CRM. Change it to https://your-domain after adding a custom domain, here and on the API. |
| `CRM_ROLE` | CRM | app | Runs the web app. Do not change. |
| `AGENT_URL` | CRM | - | The research agent on the private network. |
| `DATABASE_URL` | CRM | - | Postgres connection. |
| `ALLOWED_SIGN_IN` | CRM | - | Set on the API service. |
| `GOOGLE_CLIENT_ID` | CRM | - | Set on the API service. |
| `BETTER_AUTH_SECRET` | CRM | (secret) | Shared with the API, which signs sessions. |
| `MCP_ENCRYPTION_KEY` | CRM | - | Shared with the API. |
| `AGENT_BRIDGE_SECRET` | CRM | (secret) | Shared with the API and the agent. |
| `CRM_API_INTERNAL_URL` | CRM | - | The API on the private network; the app's /api proxy calls it. |
| `GOOGLE_CLIENT_SECRET` | CRM | (secret) | Set on the API service. |
| `CHAT_EVENT_ENCRYPTION_KEY` | CRM | - | Shared with the API. |
| `CRM_ROLE` | Cron | cron | Runs the scheduled syncs. Do not change. |
| `CRON_SECRET` | Cron | (secret) | Shared with the API. |
| `CRM_API_INTERNAL_URL` | Cron | - | The API on the private network. |
| `HOST` | Agent | :: | Listen on the private network. Do not change. |
| `API_URL` | Agent | - | The API on the private network. |
| `APP_URL` | Agent | - | Public address of the CRM. |
| `CRM_ROLE` | Agent | agent | Runs the research agent. Do not change. |
| `NODE_ENV` | Agent | production | Do not change. |
| `AGENT_PORT` | Agent | 2000 | Port of the agent on the private network. Do not change. |
| `DATABASE_URL` | Agent | - | Postgres connection. |
| `ALLOWED_SIGN_IN` | Agent | - | Set on the API service. |
| `AI_GATEWAY_API_KEY` | Agent | (secret) | Vercel AI Gateway key for the agent's model (vercel.com/docs/ai-gateway). Without it the CRM works but the research agent can't run. |
| `BETTER_AUTH_SECRET` | Agent | (secret) | Shared with the API, which signs sessions. |
| `MCP_ENCRYPTION_KEY` | Agent | - | Shared with the API. |
| `PERPLEXITY_API_KEY` | Agent | (secret) | Optional. Lets the agent search the web for people and news. |
| `AGENT_BRIDGE_SECRET` | Agent | (secret) | Shared with the API and the agent. |
| `WORKFLOW_LOCAL_DATA_DIR` | Agent | /data/workflow | Where the agent keeps its durable sessions, on the volume. Do not change. |
| `CHAT_EVENT_ENCRYPTION_KEY` | Agent | - | Shared with the API. |
| `POSTGRES_DB` | Postgres | crm | Database name. |
| `DATABASE_URL` | Postgres | - | Connection string the CRM services use. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password. |
| `PORT` | API | 3001 | Port of the API on the private network. Do not change. |
| `API_URL` | API | - | Public origin of the auth routes (the CRM app proxies /api to this service). Must match APP_URL. |
| `APP_URL` | API | - | Public address of the CRM. Change it to https://your-domain after adding a custom domain, here and on the CRM service. |
| `CRM_ROLE` | API | api | Runs the API. Do not change. |
| `NODE_ENV` | API | production | Do not change. |
| `AGENT_URL` | API | - | The research agent on the private network. |
| `CRON_SECRET` | API | (secret) | Guards the scheduled sync routes the Cron service calls. |
| `DATABASE_URL` | API | - | Postgres connection. |
| `ALLOWED_SIGN_IN` | API | - | Who may sign in: your email address, or your company's domain (acme.com). Comma-separate several. This is the whole access control. |
| `GOOGLE_CLIENT_ID` | API | - | Google OAuth client id. Sign-in needs Google or Microsoft: create a Web client at console.cloud.google.com with the redirect URI https://your-crm-domain/api/auth/callback/google. |
| `BETTER_AUTH_SECRET` | API | (secret) | Signs sessions. Changing it signs everyone out. |
| `MCP_ENCRYPTION_KEY` | API | - | Encrypts MCP connection tokens. Never change it once connections exist. |
| `AGENT_BRIDGE_SECRET` | API | (secret) | Lets the app and API talk to the research agent. |
| `MICROSOFT_CLIENT_ID` | API | - | Instead of or next to Google: a Microsoft Entra app id, with the redirect URI https://your-crm-domain/api/auth/callback/microsoft. |
| `GOOGLE_CLIENT_SECRET` | API | (secret) | Google OAuth client secret, set together with the id. |
| `MICROSOFT_CLIENT_SECRET` | API | (secret) | Microsoft client secret, set together with the id. |
| `CHAT_EVENT_ENCRYPTION_KEY` | API | - | Encrypts agent-builder chat history. Never change it once chats exist. |

## Configuration

- **Healthcheck:** `/sign-in`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/agentic-crm)
