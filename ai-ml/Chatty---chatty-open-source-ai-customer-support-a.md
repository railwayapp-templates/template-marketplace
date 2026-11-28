# Deploy Chatty on Railway

Deploy Chatty with managed Supabase: autonomous AI customer support

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chatty-open-source-ai-customer-support-a)

## About

Chatty is an open-source AI customer support platform trained on your store and documentation. It features autonomous 24/7 customer support, interactive Flow Builder, live agent takeover, WooCommerce store synchronization, meeting booking, and a voice agent interface.

Hosting Chatty on Railway deploys two coordinated services: a high-performance Python FastAPI backend (`chatty-backend`) and a Next.js 15 modern frontend web console (`chatty-frontend`). The architecture connects to your existing managed Supabase instance for Auth, PostgreSQL database, Realtime subscriptions, and Storage. Deploying on Railway gives you automated container healthchecks, public networking proxies, and seamless zero-downtime rollouts without managing underlying virtual machine infrastructure.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| chatty-frontend | [PersonaliAI/chatty](https://github.com/PersonaliAI/chatty) (root: /frontend) | Web service |
| chatty-backend | [PersonaliAI/chatty](https://github.com/PersonaliAI/chatty) (root: /backend) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NODE_ENV` | chatty-frontend | - | Environment mode (production) |
| `NEXT_PUBLIC_BACKEND_URL` | chatty-frontend | - | URL of the chatty-backend service |
| `NEXT_PUBLIC_SUPABASE_URL` | chatty-frontend | - | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | chatty-frontend | - | Supabase public anonymous key |
| `PORT` | chatty-backend | Backend server port (8000) | Backend server port (8000) |
| `SUPABASE_URL` | chatty-backend | Supabase project URL (https://<project-ref>.supabase.co) | Supabase project URL (https://<project-ref>.supabase.co) |
| `GEMINI_API_KEY` | chatty-backend | (secret) | Google Gemini API key |
| `ALLOWED_ORIGINS` | chatty-backend | - | CORS allowed origins (*) |
| `FUNCTION_SECRET` | chatty-backend | (secret) | Internal shared secret token for webhook verification |
| `SUPABASE_DB_HOST` | chatty-backend | - | Supabase direct DB host (db.<project-ref>.supabase.co) |
| `CHATTY_BACKEND_URL` | chatty-backend | - | Public backend URL domain reference |
| `DEPLOYMENT_PROFILE` | chatty-backend | - | Deployment profile (managed_supabase) |
| `BYOK_ENCRYPTION_KEY` | chatty-backend | - | 32+ character random secret string for user key encryption |
| `SUPABASE_SECRET_KEY` | chatty-backend | (secret) | Supabase service role secret key |
| `SUPABASE_DB_PASSWORD` | chatty-backend | (secret) | Supabase PostgreSQL database password |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/readyz`

**Category:** AI/ML · **Languages:** TypeScript, Python, CSS, JavaScript, MDX, PLpgSQL, HTML, Shell, PowerShell, Dockerfile

[View on Railway →](https://railway.com/deploy/chatty-open-source-ai-customer-support-a)
