# Deploy Rakazo Persistent AI Teammates on Railway

Open-source AI teammates with memory, routines and their own computers.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rakazo-v08-persistent-ai-teammates)

## About

Rakazo is an open-source, self-hosted AI agent for persistent teammates: bots with their own chats, memory, routines and computers, on the model you choose. This community template runs Rakazo v0.8.0 from the official images as separate web, API and worker services with Postgres and a Railway Bucket, private from the first minute.

Rakazo is a long-running app, not a static site. The API runs chat turns, the worker runs routines and background jobs, the web server serves the app and forwards API calls, and Postgres holds everything plus the job queue. Bots can also get a computer (Linux desktop, browser, terminal, files) from a sandbox provider. Railway cannot run Docker computers, so this template uses upstream's remote providers: Railway sandboxes in your own project, or E2B, Daytona or Boat. Without one, Rakazo still boots and chat works. Your account exists before the app goes online, public sign-up is closed, and only the web service is public.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| API | [baranberkay96/rakazo-railway](https://github.com/baranberkay96/rakazo-railway) (branch: main) (root: /services/rakazo) | Worker |
| Worker | [baranberkay96/rakazo-railway](https://github.com/baranberkay96/rakazo-railway) (branch: main) (root: /services/rakazo) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Web | `ghcr.io/elie222/rakazo/app:v0.8.0@sha256:908045c3b393f4d948ea6bed9cd86ab77fd32d467d2fdfa042805b34c5b851ea` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | API | 3100 | Port the API listens on; Railway's healthcheck (GET /ready) uses it. Keep equal to API_PORT. |
| `API_URL` | API | - | Public base URL used in links and webhooks (upstream variable). Follows RAKAZO_PUBLIC_ORIGIN. |
| `API_HOST` | API | :: | Listen address. :: answers on the private network over IPv4 and IPv6; the API has no public domain. |
| `API_PORT` | API | 3100 | Port the API listens on (upstream variable). Keep equal to PORT. |
| `DATA_DIR` | API | /data | Local cache and staging folder. Bot homes and files are stored in the Bucket, so no volume is needed. |
| `NODE_ENV` | API | production | Runtime mode. |
| `LOG_LEVEL` | API | info | Log verbosity: debug, info, warn, error or off. |
| `EMAIL_FROM` | API | - | Optional sender, for example Rakazo <hello@mail.example.com>, on a domain verified at the email provider. |
| `WEB_ORIGIN` | API | - | Web app origin for cookies, CORS and passkeys (upstream variable). Follows RAKAZO_PUBLIC_ORIGIN. |
| `E2B_API_KEY` | API | (secret) | Optional. E2B key, used when SANDBOX_PROVIDER=e2b. |
| `OWNER_EMAIL` | API | - | Your email. Before the app goes online, an account with this email and OWNER_PASSWORD is created. Public sign-up stays closed. |
| `BOAT_API_KEY` | API | (secret) | Optional. Boat (boat.dev) key, used when SANDBOX_PROVIDER=boat. |
| `DATABASE_URL` | API | - | App login (rakazo_app, row-level security enforced). Created by the pre-deploy migration. |
| `AGENT_RUNTIME` | API | pi | Agent runtime (upstream default). |
| `EMAIL_API_KEY` | API | (secret) | Optional Resend sending key (domain-restricted), with EMAIL_PROVIDER=resend. |
| `WAKEUP_DRIVER` | API | graphile | Job queue in Postgres (Graphile Worker); no Redis needed. |
| `EMAIL_PROVIDER` | API | - | Optional: resend to send password-reset and sign-in emails over Resend's HTTP API. |
| `ENCRYPTION_KEY` | API | - | Encrypts stored credentials, chat content and files. Generated at deploy. Back it up and never change it: data cannot be read without it. |
| `OWNER_PASSWORD` | API | (secret) | Generated password for OWNER_EMAIL (16+ characters). Copy it from here to sign in; change it in account settings. Later edits do not reset it. |
| `BETTER_AUTH_URL` | API | - | Sign-in origin (upstream variable). Follows RAKAZO_PUBLIC_ORIGIN. |
| `DAYTONA_API_KEY` | API | (secret) | Optional. Daytona key, used when SANDBOX_PROVIDER=daytona. |
| `SANDBOX_IDLE_MS` | API | 600000 | A computer stops after this many idle milliseconds (10 minutes); its files are saved first. Paid computers stop billing when stopped. |
| `SIGNUPS_ENABLED` | API | false | Public sign-up. false keeps this a private install; true with SIGNUP_ALLOWLIST lets listed emails register (needs email set up). |
| `TRUSTED_PROXIES` | API | - | Only the Web service may report a client address, so sign-in rate limits and logs see the real visitor. |
| `CLIENT_IP_HEADER` | API | x-real-ip | Header with the visitor's address: Railway's edge sets X-Real-IP and the Web service passes it on unchanged. |
| `COMPOSIO_API_KEY` | API | (secret) | Optional Composio key for connected apps (Gmail, Slack, GitHub and more). |
| `PI_DEFAULT_MODEL` | API | - | Optional deployment model id. Empty uses the provider's upstream default. Pick a vision model so screen tools work. |
| `SANDBOX_PROVIDER` | API | railway | Where bot computers run: railway (needs RAILWAY_API_TOKEN), e2b, daytona, boat, or none. Without the matching key, computers stay off and chat works. |
| `ANTHROPIC_API_KEY` | API | (secret) | Optional deployment model key, used with PI_DEFAULT_PROVIDER=anthropic. |
| `BETTER_AUTH_SECRET` | API | (secret) | Signs sessions. Generated at deploy; changing it signs everyone out. |
| `CONTENT_ENCRYPTION` | API | on | on encrypts messages, memory and files at rest (upstream default for servers); off stores new content readable. |
| `OPENROUTER_API_KEY` | API | (secret) | Optional deployment model key (OpenRouter). Leave empty to connect a model in Settings, Models after signing in. |
| `PI_DEFAULT_PROVIDER` | API | - | Optional deployment model provider: openrouter (default when empty), anthropic or deepseek. |
| `SCREEN_PROXY_SECRET` | API | (secret) | Signs links to a bot computer's live screen. Generated at deploy; Web reads it from here. |
| `RAKAZO_PUBLIC_ORIGIN` | API | - | Public HTTPS address of the app. After attaching a custom domain to Web, set https://{your-domain} here and RAKAZO_HOST on Web. |
| `OBJECT_STORAGE_BUCKET` | API | - | Railway Bucket for bot computer homes and files (encrypted before upload). Shared by API and Worker. |
| `OBJECT_STORAGE_REGION` | API | - | Region of the Railway Bucket. |
| `COMPUTER_MAX_ACTIVE_MS` | API | 7200000 | Longest uninterrupted run of a paid computer (2 hours) unless a run or person is using it. 0 turns the cap off. |
| `DATABASE_MIGRATION_URL` | API | - | Database owner, used only by the pre-deploy step (migrations, app login). Removed from the API's environment before it starts. |
| `RAKAZO_DB_APP_PASSWORD` | API | (secret) | Password of the rakazo_app login, generated at deploy (hex, URL-safe). A change applies on the next deploy. |
| `OBJECT_STORAGE_ENDPOINT` | API | - | S3 endpoint of the Railway Bucket. |
| `OBJECT_STORAGE_PATH_STYLE` | API | false | Railway Buckets use virtual-hosted-style URLs. |
| `OBJECT_STORAGE_ACCESS_KEY_ID` | API | - | Access key of the Railway Bucket. |
| `SANDBOX_MAX_COMPUTERS_PER_USER` | API | (secret) | Most computers one user's bots may have (cost guard). 0 = no cap. |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | API | (secret) | Secret key of the Railway Bucket. |
| `API_URL` | Worker | - | Public base URL used in links the worker sends. |
| `DATA_DIR` | Worker | /data | Local cache and staging folder; homes and files live in the Bucket. |
| `NODE_ENV` | Worker | production | Runtime mode. |
| `LOG_LEVEL` | Worker | - | Same as the API. |
| `E2B_API_KEY` | Worker | (secret) | Same as the API. |
| `BOAT_API_KEY` | Worker | (secret) | Same as the API. |
| `DATABASE_URL` | Worker | - | Same app login as the API (row-level security enforced). |
| `AGENT_RUNTIME` | Worker | - | Same as the API. |
| `WAKEUP_DRIVER` | Worker | - | Same as the API. |
| `ENCRYPTION_KEY` | Worker | - | Same key as the API. |
| `DAYTONA_API_KEY` | Worker | (secret) | Same as the API. |
| `SANDBOX_IDLE_MS` | Worker | - | Same as the API. |
| `COMPOSIO_API_KEY` | Worker | (secret) | Same as the API. |
| `PI_DEFAULT_MODEL` | Worker | - | Same as the API. |
| `SANDBOX_PROVIDER` | Worker | - | Same computer provider as the API (routines use computers too). Change it on the API. |
| `ANTHROPIC_API_KEY` | Worker | (secret) | Same as the API. |
| `CONTENT_ENCRYPTION` | Worker | - | Same setting as the API. |
| `OPENROUTER_API_KEY` | Worker | (secret) | Same as the API (routines run here). |
| `PI_DEFAULT_PROVIDER` | Worker | - | Same as the API. |
| `RAKAZO_API_READY_URL` | Worker | - | The worker waits (up to 15 minutes) until the API answers here, so the schema is migrated before jobs start. |
| `OBJECT_STORAGE_BUCKET` | Worker | - | Same Railway Bucket as the API. |
| `OBJECT_STORAGE_REGION` | Worker | - | Region of the Railway Bucket. |
| `COMPUTER_MAX_ACTIVE_MS` | Worker | - | Same as the API. |
| `OBJECT_STORAGE_ENDPOINT` | Worker | - | S3 endpoint of the Railway Bucket. |
| `OBJECT_STORAGE_PATH_STYLE` | Worker | - | Same setting as the API. |
| `OBJECT_STORAGE_ACCESS_KEY_ID` | Worker | - | Access key of the Railway Bucket. |
| `SANDBOX_MAX_COMPUTERS_PER_USER` | Worker | (secret) | Same as the API. |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | Worker | (secret) | Secret key of the Railway Bucket. |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot. |
| `DATABASE_URL` | Postgres | - | Owner connection string on the private network. Only the API's pre-deploy step uses it. |
| `POSTGRES_USER` | Postgres | (secret) | Owner (superuser) created on first boot. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Owner password, generated at deploy (letters only, URL-safe). |
| `PORT` | Web | 5173 | Port of the web app (Vite preview server). The public domain and Railway's healthcheck use it; keep 5173. |
| `NODE_ENV` | Web | production | Runtime mode. |
| `RAKAZO_HOST` | Web | - | Hostname the web server answers to. After attaching a custom domain, set it to that hostname (no https://). |
| `API_PROXY_TARGET` | Web | - | Private address of the API. The web server forwards /api and /rpc there, so the API has no public domain. |
| `RAKAZO_IMAGE_TAG` | Web | v0.8.0 | Version label the web app reports. Informational; the image digest decides the version. |
| `RAYON_NUM_THREADS` | Web | 4 | Threads the Vite preview server uses to bundle its config at start (it would otherwise start one per host CPU). |
| `SCREEN_PROXY_SECRET` | Web | (secret) | Shared with the API: signs the links that open a bot computer's live screen. |
| `RAKAZO_ALLOWED_HOSTS` | Web | healthcheck.railway.app | Extra hostnames the web server accepts, comma-separated. Keep healthcheck.railway.app so Railway's healthcheck passes. |

## Configuration

- **Start command:** `/opt/rakazo-railway/rakazo-railway api`
- **Healthcheck:** `/ready`
- **Start command:** `/opt/rakazo-railway/rakazo-railway worker`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'cd /app/apps/web && exec node_modules/.bin/vite preview --host :: --port "${PORT:-5173}"'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Tags:** rakazo, ai-agents, ai-teammates, computer-use, sandboxes · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/rakazo-v08-persistent-ai-teammates)
