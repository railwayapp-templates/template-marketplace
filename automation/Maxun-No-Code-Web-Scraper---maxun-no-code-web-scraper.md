# Deploy Maxun No-Code Web Scraper on Railway

Maxun no-code web scraper behind a password gateway, with Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/maxun-no-code-web-scraper)

## About

Maxun is an open source, no-code web data extraction platform. Record a robot by clicking through a site in a live browser, then run it on demand, on a schedule, or through the REST API and SDK to get lists, text, markdown, HTML and screenshots back. Plain scraping needs no API keys; AI features (LLM robots, Smart Query, summaries) can use Anthropic, OpenAI or Ollama.

This template runs the full Maxun stack on Railway behind a single public Caddy gateway. Maxun has no setting to turn off public sign up, and any signed in user can make the server fetch any URL, so the gateway asks for a username and password before anyone can see the app or register. Without it, anyone who finds the domain could use your instance as a scraping proxy. The REST API under `/api` skips the prompt because it already requires a Maxun API key.

First steps after deploy:

1. Open the **maxun-gateway** service, copy `UI_USERNAME` and `UI_PASSWORD` from its Variables tab, then open its public domain.
2. Enter those credentials in the browser prompt, then click **Register** in Maxun and create your account.
3. Create a robot (Recorder or Scrape), run it, and view the results under Runs.
4. For API access, open **API Key** in the Maxun menu, generate a key, and call `https:///api/...` with the `x-api-key` header.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RustFS | `rustfs/rustfs:1.0.4` | Database |
| maxun-backend | `getmaxun/maxun-backend:v0.1.0` | Worker |
| maxun-gateway | `caddy:2.11-alpine` | Web service |
| maxun-browser | `getmaxun/maxun-browser:v0.0.2` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| maxun-frontend | `getmaxun/maxun-frontend:v0.1.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | RustFS | 9000 | S3 API port. RustFS binds [::]:9000 by default (dual stack). Railway's healthcheck probes $PORT. |
| `RUSTFS_VOLUMES` | RustFS | /data | Data directory (the Railway volume). |
| `RUSTFS_ACCESS_KEY` | RustFS | - | Root access key. Referenced by maxun-backend as MINIO_ACCESS_KEY. |
| `RUSTFS_SECRET_KEY` | RustFS | (secret) | Root secret key. Referenced by maxun-backend as MINIO_SECRET_KEY. |
| `PORT` | maxun-backend | 8080 | Must equal BACKEND_PORT. Railway's healthcheck probes $PORT. |
| `DB_HOST` | maxun-backend | - | Postgres host on the private network. |
| `DB_NAME` | maxun-backend | - | Postgres database. Tables are created by Sequelize sync on boot; graphile-worker creates its own schema. |
| `DB_PORT` | maxun-backend | 5432 | Postgres port. |
| `DB_USER` | maxun-backend | (secret) | Postgres user. |
| `NODE_ENV` | maxun-backend | production | Upstream default for the Docker image. |
| `JWT_SECRET` | maxun-backend | (secret) | Signs the login cookie (token). Rotating it signs every user out. |
| `MINIO_PORT` | maxun-backend | 9000 | S3 API port. Maxun always talks plain HTTP to it (useSSL is hardcoded off). |
| `PUBLIC_URL` | maxun-backend | - | Public URL of the UI (the gateway). Used as the CORS origin and for OAuth redirects back to the app. |
| `BACKEND_URL` | maxun-backend | - | Public URL of the backend. The gateway serves the UI and the API on one origin, so this equals PUBLIC_URL (as the upstream reverse proxy guide recommends). |
| `DB_PASSWORD` | maxun-backend | (secret) | Postgres password. |
| `BACKEND_PORT` | maxun-backend | 8080 | Port the Express server listens on (hardcoded bind 0.0.0.0). |
| `ENCRYPTION_KEY` | maxun-backend | - | AES-256 key for stored proxy credentials and LLM keys. Must be exactly 64 hex characters. Never rotate it after storing secrets, or they become unreadable. |
| `MINIO_ENDPOINT` | maxun-backend | - | S3 host (RustFS, a maintained S3 compatible server, stands in for upstream MinIO). Maxun creates the maxun-run-screenshots and maxun-documents buckets itself. |
| `OPENAI_API_KEY` | maxun-backend | (secret) | Optional. Alternative LLM provider for AI features. |
| `SESSION_SECRET` | maxun-backend | (secret) | Signs express-session cookies (used by the Google Sheets and Airtable OAuth flows). |
| `BROWSER_WS_HOST` | maxun-backend | - | Private host of the Maxun browser service. The backend reads the Playwright websocket endpoint from http://BROWSER_WS_HOST:BROWSER_HEALTH_PORT/health. |
| `MAXUN_TELEMETRY` | maxun-backend | false | Upstream telemetry to PostHog. Off by default here because the events include user emails, robot definitions and prompts. Set to true to opt in. |
| `OLLAMA_BASE_URL` | maxun-backend | - | Optional. Ollama endpoint for AI features, for example http://ollama.railway.internal:11434 or https://ollama.com with OLLAMA_API_KEY. |
| `GOOGLE_CLIENT_ID` | maxun-backend | - | Optional. Google OAuth client for the Google Sheets integration. |
| `MINIO_ACCESS_KEY` | maxun-backend | - | S3 access key (RustFS root user). |
| `MINIO_PUBLIC_URL` | maxun-backend | - | Base URL browsers use to load run screenshots. The gateway forwards /maxun-run-screenshots/* to RustFS, so this is the gateway URL. |
| `MINIO_SECRET_KEY` | maxun-backend | (secret) | S3 secret key (RustFS root password). |
| `ANTHROPIC_API_KEY` | maxun-backend | (secret) | Optional. Only needed for AI features (LLM robots, Smart Query, summaries). Plain scraping works without any key. |
| `AIRTABLE_CLIENT_ID` | maxun-backend | - | Optional. Airtable OAuth client for the Airtable integration. |
| `WORKER_CONCURRENCY` | maxun-backend | 10 | Maximum robot runs processed at once (upstream default 10). Each run opens a page in the browser service, so lower it on small plans. |
| `BROWSER_HEALTH_PORT` | maxun-backend | - | Health port of the browser service (3002). |
| `GOOGLE_REDIRECT_URI` | maxun-backend | - | Optional. Set to https://<gateway domain>/auth/google/callback when using the Google Sheets integration. |
| `GOOGLE_CLIENT_SECRET` | maxun-backend | (secret) | Optional. Google OAuth client secret. |
| `AIRTABLE_REDIRECT_URI` | maxun-backend | - | Optional. Set to https://<gateway domain>/auth/airtable/callback when using the Airtable integration. |
| `PORT` | maxun-gateway | 8080 | Port the Caddy gateway listens on. Railway's healthcheck and the public domain both target it. |
| `UI_PASSWORD` | maxun-gateway | (secret) | Password for the gateway login prompt. Generated on deploy; change it here at any time and the gateway picks it up on restart. |
| `UI_USERNAME` | maxun-gateway | (secret) | Username for the browser login prompt that guards the whole Maxun UI, including sign up. Maxun has no switch to disable self registration, so this gate is what keeps strangers from claiming the instance. |
| `BACKEND_UPSTREAM` | maxun-gateway | - | Private address of the Maxun backend (API, auth, socket.io). /api/* is passed through without the login prompt because it is protected by Maxun API keys. |
| `STORAGE_UPSTREAM` | maxun-gateway | - | Private address of the RustFS S3 API. Only anonymous GET and HEAD under /maxun-run-screenshots/ are forwarded, so run screenshots render in the UI while every other bucket and every write stays private. |
| `FRONTEND_UPSTREAM` | maxun-gateway | - | Private address of the Maxun frontend (static React build). |
| `PORT` | maxun-browser | 3002 | Must equal BROWSER_HEALTH_PORT. Railway's healthcheck probes $PORT. |
| `NODE_ENV` | maxun-browser | production | Upstream compose value. |
| `BROWSER_WS_HOST` | maxun-browser | - | Host written into the advertised websocket endpoint (replaces localhost). Must be this service's private domain. |
| `BROWSER_WS_PORT` | maxun-browser | 3001 | Playwright browser server websocket port (private only, no auth). |
| `BROWSER_HEALTH_PORT` | maxun-browser | 3002 | Health server port. /health returns the websocket endpoint the backend connects to. |
| `POSTGRES_DB` | Postgres | maxun | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `PORT` | maxun-frontend | 5173 | Must equal FRONTEND_PORT. Railway's healthcheck probes $PORT. |
| `FRONTEND_PORT` | maxun-frontend | 5173 | Port `serve` listens on (dual stack). |
| `VITE_BACKEND_URL` | maxun-frontend | - | Backend URL the browser calls. The image replaces the __VITE_BACKEND_URL__ placeholder in the built bundle at container start, so the prebuilt image works on any domain. It is the gateway URL because the UI and API share one origin (the login cookie is SameSite=Lax and would not be sent across two railway.app subdomains). |

## Configuration

- **Healthcheck:** `/health`
- **Volume:** `/data`
- **Healthcheck:** `/`
- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7VUlfVVNFUk5BTUU6P1VJX1VTRVJOQU1FIGlzIHJlcXVpcmVkfSIKOiAiJHtVSV9QQVNTV09SRDo/VUlfUEFTU1dPUkQgaXMgcmVxdWlyZWR9Igo6ICIke0JBQ0tFTkRfVVBTVFJFQU06P0JBQ0tFTkRfVVBTVFJFQU0gaXMgcmVxdWlyZWR9Igo6ICIke0ZST05URU5EX1VQU1RSRUFNOj9GUk9OVEVORF9VUFNUUkVBTSBpcyByZXF1aXJlZH0iCjogIiR7U1RPUkFHRV9VUFNUUkVBTTo/U1RPUkFHRV9VUFNUUkVBTSBpcyByZXF1aXJlZH0iCkhBU0g9IiQoY2FkZHkgaGFzaC1wYXNzd29yZCAtLXBsYWludGV4dCAiJFVJX1BBU1NXT1JEIikiCmNhdCA+IC9ldGMvY2FkZHkvQ2FkZHlmaWxlIDw8RU9GCnsKCWF1dG9faHR0cHMgb2ZmCglhZG1pbiBvZmYKCXNlcnZlcnMgewoJCXByb3RvY29scyBoMSBoMmMKCX0KfQo6JFBPUlQgewoJaGFuZGxlIC9nYXRld2F5LWhlYWx0aCB7CgkJcmVzcG9uZCAib2siIDIwMAoJfQoJQGJhY2tlbmQgcGF0aCAvYXV0aCAvYXV0aC8qIC9zdG9yYWdlIC9zdG9yYWdlLyogL3JlY29yZCAvcmVjb3JkLyogL3dvcmtmbG93IC93b3JrZmxvdy8qIC9wcm94eS8qIC93ZWJob29rIC93ZWJob29rLyogL2ludGVncmF0aW9uLyogL2FwaS1kb2NzIC9hcGktZG9jcy8qIC9zb2NrZXQuaW8vKgoJQHNjcmVlbnNob3RzIHsKCQltZXRob2QgR0VUIEhFQUQKCQlwYXRoIC9tYXh1bi1ydW4tc2NyZWVuc2hvdHMvKgoJfQoJaGFuZGxlIEBzY3JlZW5zaG90cyB7CgkJcmV2ZXJzZV9wcm94eSAkU1RPUkFHRV9VUFNUUkVBTSB7CgkJCWhlYWRlcl91cCBIb3N0IHt1cHN0cmVhbV9ob3N0cG9ydH0KCQl9Cgl9CgloYW5kbGUgL2FwaS8qIHsKCQlyZXZlcnNlX3Byb3h5ICRCQUNLRU5EX1VQU1RSRUFNCgl9CgloYW5kbGUgewoJCWJhc2ljX2F1dGggewoJCQkkVUlfVVNFUk5BTUUgJEhBU0gKCQl9CgkJaGFuZGxlIEBiYWNrZW5kIHsKCQkJcmV2ZXJzZV9wcm94eSAkQkFDS0VORF9VUFNUUkVBTQoJCX0KCQloYW5kbGUgewoJCQlyZXZlcnNlX3Byb3h5ICRGUk9OVEVORF9VUFNUUkVBTQoJCX0KCX0KfQpFT0YKZXhlYyBjYWRkeSBydW4gLS1jb25maWcgL2V0Yy9jYWRkeS9DYWRkeWZpbGUgLS1hZGFwdGVyIGNhZGR5ZmlsZQo= | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/maxun-no-code-web-scraper)
