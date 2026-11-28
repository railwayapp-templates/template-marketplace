# Deploy Open Executive on Railway

AI executive team: one persona backed by 8 specialist agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-executive)

## About

[Open Executive](https://github.com/ForeactLabs/OpenExecutive) is an AI-powered virtual executive team: a single coherent executive persona backed by 8 specialist agents, with a FastAPI backend and a Next.js web app. It keeps episodic memory, a people roster, scheduled briefings and a company knowledge base, and can connect to Slack, Telegram, Google Workspace and Microsoft 365.

This template runs the two official containers from the project's GitHub Container Registry:

- **openexecutive-api**: the FastAPI backend (port 8000), private only, reached by the UI over Railway's private network.
- **openexecutive-ui**: the Next.js web app (port 3000) with a public Railway domain. It proxies every API call server side.
- **Volume** mounted at `/data` on the API: SQLite episodic memory, ChromaDB vector index, company profile and uploaded documents.
- **Generated secrets**: `BACKEND_SHARED_SECRET` (shared by UI and API, gates every API route) and `AUTH_SECRET` (signs the UI session).
- **Auth**: the API runs with `OE_PUBLIC_DEPLOYMENT=1`, so it refuses to boot without the shared secret. The UI redirects every page to `/signin`, which accepts only Google or OpenID Connect sign-ins whose verified email is on `ALLOWED_EMAILS` (or the People roster).

**After deploy:**

1. In Google Cloud Console create an OAuth client (Web application). Add `https://YOUR-RAILWAY-DOMAIN` as an authorized JavaScript origin and `https://YOUR-RAILWAY-DOMAIN/api/auth/callback/google` as an authorized redirect URI.
2. On the openexecutive-ui service set `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET` and `ALLOWED_EMAILS` (your email). For SSO instead, set `AUTH_OIDC_ISSUER`, `AUTH_OIDC_ID` and `AUTH_OIDC_SECRET` with the redirect URI `https://YOUR-RAILWAY-DOMAIN/api/auth/callback/oidc`.
3. Make sure `ANTHROPIC_API_KEY` and `EXEC_EMAIL_ADDRESS` are set on openexecutive-api (asked at deploy time).
4. Open `https://YOUR-RAILWAY-DOMAIN`, sign in, and run the onboarding wizard. A "no company profile" message before onboarding is expected.
5. Optional integrations (Slack, Telegram, Google Workspace, Microsoft 365, Honcho) are configured with extra variables on openexecutive-api; see the project's `.env.example`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openexecutive-api | `ghcr.io/foreactlabs/openexecutive-api:main` | Database |
| openexecutive-ui | `ghcr.io/foreactlabs/openexecutive-ui:main` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | openexecutive-api | 8000 | Port the API listens on. |
| `EPISODIC_DB_PATH` | openexecutive-api | /data/episodic_memory.db | SQLite database for memory, people, alerts and scheduled actions. |
| `ANTHROPIC_API_KEY` | openexecutive-api | (secret) | Anthropic API key used for every agent call. Required; the API will not start without it. |
| `VECTOR_STORE_PATH` | openexecutive-api | /data/chroma_db | ChromaDB vector index location on the volume. |
| `EXEC_EMAIL_ADDRESS` | openexecutive-api | - | The Executive's own mailbox address (e.g. exec@yourcompany.com). Required; used for Gmail/Outlook identity. |
| `COMPANY_PROFILE_PATH` | openexecutive-api | /data/company/profile.yaml | Company profile written by the onboarding wizard. |
| `OE_PUBLIC_DEPLOYMENT` | openexecutive-api | 1 | Marks this as an internet-facing install; the API refuses to boot without BACKEND_SHARED_SECRET. |
| `BACKEND_SHARED_SECRET` | openexecutive-api | (secret) | Shared secret gating every API route via the x-api-key header. The UI uses the same value. |
| `BACKEND_ALLOWED_ORIGINS` | openexecutive-api | - | UI origin allowed through CORS. Update if you add a custom domain. |
| `PORT` | openexecutive-ui | 3000 | Port the UI listens on. |
| `AUTH_URL` | openexecutive-ui | - | Public origin of the UI, used for sign-in redirects. |
| `AUTH_SECRET` | openexecutive-ui | (secret) | Auth.js secret that signs and encrypts the session cookie. |
| `AUTH_OIDC_ID` | openexecutive-ui | - | OpenID Connect client ID. |
| `ALLOWED_EMAILS` | openexecutive-ui | - | Comma-separated emails allowed to sign in (put your own email here). Set after deploy, once the Railway domain is known. Until a sign-in provider and ALLOWED_EMAILS are set, nobody can sign in (fails closed). |
| `AUTH_GOOGLE_ID` | openexecutive-ui | - | Google OAuth client ID. Set after deploy, once the Railway domain is known. Google redirect URI: https://YOUR-RAILWAY-DOMAIN/api/auth/callback/google. Until a sign-in provider and ALLOWED_EMAILS are set, nobody can sign in (fails closed). |
| `AUTH_OIDC_NAME` | openexecutive-ui | - | Label for the SSO button, e.g. Okta. |
| `AUTH_TRUST_HOST` | openexecutive-ui | true | Trust the Railway proxy host headers. |
| `AUTH_OIDC_ISSUER` | openexecutive-ui | - | OpenID Connect issuer URL for SSO sign-in instead of or besides Google. |
| `AUTH_OIDC_SECRET` | openexecutive-ui | (secret) | OpenID Connect client secret. |
| `BACKEND_BASE_URL` | openexecutive-ui | - | Private-network URL of the API used by the UI proxy. |
| `AUTH_GOOGLE_SECRET` | openexecutive-ui | (secret) | Google OAuth client secret. Set after deploy, once the Railway domain is known. Google redirect URI: https://YOUR-RAILWAY-DOMAIN/api/auth/callback/google. Until a sign-in provider and ALLOWED_EMAILS are set, nobody can sign in (fails closed). |
| `OE_PUBLIC_DEPLOYMENT` | openexecutive-ui | 1 | Internet-facing install; keeps local (password-less) login disabled. |
| `BACKEND_SHARED_SECRET` | openexecutive-ui | (secret) | Same shared secret as the API. |

## Configuration

- **Start command:** `uvicorn openexecutive.api.main:app --host 0.0.0.0 --port 8000`
- **Healthcheck:** `/health`
- **Volume:** `/data`
- **Healthcheck:** `/signin`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/open-executive)
