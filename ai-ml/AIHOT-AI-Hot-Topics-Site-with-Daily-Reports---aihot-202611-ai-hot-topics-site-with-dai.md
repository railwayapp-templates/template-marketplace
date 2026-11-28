# Deploy AIHOT AI Hot Topics Site with Daily Reports on Railway

Self-hosted AI news site: LLM-scored picks, trending events, daily reports

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/aihot-202611-ai-hot-topics-site-with-dai)

## About

AIHOT is an open-source news site that runs itself. It collects items from your sources, lets a language model screen and score each one twice, writes a headline and summary, groups reports of the same story into one event, ranks events by how many sources discuss them, and publishes a daily report.

This community template runs AIHOT's snapshot 2026.11 (upstream has no releases, so it builds a pinned commit, checksum-verified) the way upstream's Docker setup does: a site process, an API and a background worker on PostgreSQL 17, with a Caddy front for compression and security headers, and daily backups to a Railway Bucket.

Read this before deploying: **the interface and everything the site writes are in Simplified Chinese** (upstream design). The 18 demo sources are English AI news feeds. You need an API key for an OpenAI-compatible model service; DeepSeek is the default. The admin password is generated for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gateway | [baranberkay96/aihot-railway](https://github.com/baranberkay96/aihot-railway) (branch: main) (root: /services/gateway) | Web service |
| Backend | [baranberkay96/aihot-railway](https://github.com/baranberkay96/aihot-railway) (branch: main) (root: /services/aihot) | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Web | [baranberkay96/aihot-railway](https://github.com/baranberkay96/aihot-railway) (branch: main) (root: /services/aihot) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Gateway | 8080 | Port Caddy listens on; the public domain and Railway's healthcheck (/gateway-health) use it. |
| `AIHOT_WEB_UPSTREAM` | Gateway | - | Private host:port of the Web service that Caddy forwards every request to. |
| `PORT` | Backend | 3001 | API port (dual-stack ::). Railway's healthcheck calls /api/health here, which also checks the database. |
| `SITE_URL` | Backend | - | Same public address as Web (change it there). |
| `LLM_MODEL` | Backend | deepseek-flash | Model every step uses unless changed per step in the admin (Models page) or with PREFILTER_MODEL, SCORE_MODEL, ... |
| `LLM_VISION` | Backend | false | true if the model accepts images (selected items then also use their first image). |
| `LLM_API_KEY` | Backend | (secret) | Required for selection and write-ups: API key of any OpenAI-compatible model service (DeepSeek by default). The site boots without it, but items wait unscored until it is set. Billed by that provider. |
| `DATABASE_URL` | Backend | - | PostgreSQL over the private network. |
| `GITHUB_TOKEN` | Backend | (secret) | Optional read-only GitHub token for JSON sources on api.github.com (higher rate limit). |
| `INGEST_TOKEN` | Backend | (secret) | Optional token (16+ characters) that turns on POST /api/ingest/items for your own scripts to push items; empty keeps the endpoint off. |
| `JINA_API_KEY` | Backend | (secret) | Optional, paid per request: Jina Reader key, a browser-rendered fallback when a page's full text cannot be fetched. |
| `LLM_BASE_URL` | Backend | https://api.deepseek.com/v1 | OpenAI-compatible base URL of the model service, e.g. https://api.openai.com/v1 or https://openrouter.ai/api/v1. |
| `ADMIN_PASSWORD` | Backend | (secret) | Password for /admin, generated at deploy (at least 12 characters). Changing it signs out existing admin sessions. |
| `LLM_EXTRA_JSON` | Backend | {"thinking":{"type":"disabled"}} | Provider-specific request fields as JSON. The default turns DeepSeek's thinking off; clear it for providers that reject unknown fields (OpenAI). |
| `SESSION_SECRET` | Backend | (secret) | Signs admin sessions; generated. Rotating it signs everyone out. |
| `COLLECT_ENABLED` | Backend | true | Safety valve: only 'true' fetches sources (and their icons). Set false to pause collection. |
| `EMBEDDING_MODEL` | Backend | - | Embedding model, e.g. text-embedding-3-small. |
| `TEMPLATE_BACKUPS` | Backend | true | false turns the daily backup to the Bucket off. |
| `AIHOT_SOURCE_REPO` | Backend | - | Build your own fork: owner/name of a public GitHub repo made from AIHOT. Empty = KKKKhazix/AIHOT. Web uses the same value. |
| `EMBEDDING_API_KEY` | Backend | (secret) | Key for EMBEDDING_BASE_URL. |
| `INGEST_RATE_LIMIT` | Backend | 10 | Pushes per client and minute on /api/ingest/items (upstream compose default); 0 turns the limit off. |
| `EMBEDDING_BASE_URL` | Backend | - | Optional OpenAI-compatible /embeddings service (e.g. https://api.openai.com/v1) for better event grouping and heat; empty = text-overlap matching. |
| `SOCIALDATA_API_KEY` | Backend | (secret) | Optional, paid per request: SocialData key for X (Twitter) account sources. Budget limits are in the admin settings. |
| `AIHOT_SOURCE_COMMIT` | Backend | - | Full 40-character commit SHA to build. Empty = the pinned snapshot 0ce2d00fd80b (2026-11-07). |
| `AIHOT_SOURCE_SHA256` | Backend | - | SHA-256 of the commit's codeload tarball; verified when set (the pinned snapshot is always verified). The build log prints it. |
| `MODEL_CALLS_ENABLED` | Backend | true | Safety valve: only 'true' calls models. Set false to stop all model spending. |
| `LLM_REASONING_TOKENS` | Backend | (secret) | Only for reasoning models: extra output tokens per call for the reasoning, e.g. 4000 (set it when calls fail with finish_reason=length). |
| `IMG_PROXY_SIGN_SECRET` | Backend | (secret) | Signs image-proxy URLs so the proxy only fetches images the site itself links; generated. |
| `TEMPLATE_SEED_SOURCES` | Backend | true | Each deploy adds the sources of industry/sources.json that are missing (18 AI news feeds upstream). Pause unwanted sources in the admin instead of deleting them, or set false. |
| `DB_BACKUP_STORE_BUCKET` | Backend | - | Bucket the backups go to (daily/, weekly/, monthly/ prefixes). |
| `DB_BACKUP_STORE_REGION` | Backend | - | Bucket region for request signing. |
| `TEMPLATE_BACKUP_ON_BOOT` | Backend | false | true runs one backup right after each start (to test the Bucket wiring or before an upgrade); set it back to false afterwards. |
| `TEMPLATE_BACKUP_ENDPOINT` | Backend | - | Bucket endpoint; the template derives DB_BACKUP_STORE_DOMAIN ({bucket}.{endpoint host}, virtual-hosted style) from it. |
| `DB_BACKUP_STORE_SECRET_ID` | Backend | (secret) | Bucket access key for the daily backup (pg_dump + uploads, 04:10 China time). |
| `DB_BACKUP_STORE_SECRET_KEY` | Backend | (secret) | Bucket secret key for the daily backup. |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot; AIHOT's migrations create its tables (and pg_trgm) here. |
| `DATABASE_URL` | Postgres | - | Private connection string; Backend references it. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated at deploy (letters only, so it is safe inside DATABASE_URL). Changing it later needs ALTER USER too. |
| `PORT` | Web | 3000 | Port of the web server (dual-stack ::); Railway's healthcheck uses it at /terms, a page that renders without the API. |
| `SITE_URL` | Web | - | Address readers use. Links, RSS, sitemap, share images and MCP host checks use it; set https://{your-domain} after adding a custom domain (Backend follows). |
| `TRUST_PROXY` | Web | true | Read the visitor address from X-Forwarded-For (set by the Gateway) so sign-in and feedback limits count real visitors. Keep true: Web has no public domain. |
| `API_BASE_URL` | Web | - | Backend API over the private network: page data (SSR) and every API-owned path (/api/*, RSS, sitemap, images, MCP) is proxied there. |
| `AIHOT_SOURCE_REPO` | Web | - | Build source, from Backend (both services must run the same code). |
| `AIHOT_SOURCE_COMMIT` | Web | - | Build source commit, from Backend. |
| `AIHOT_SOURCE_SHA256` | Web | - | Build source checksum, from Backend. |

## Configuration

- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/app/railway/entrypoint.sh backend`
- **Healthcheck:** `/api/health`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/app/railway/entrypoint.sh web`
- **Healthcheck:** `/terms`

**Category:** AI/ML · **Tags:** aihot, ai-news, news-aggregator, hot-topics, daily-digest · **Languages:** Dockerfile, Shell, JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/aihot-202611-ai-hot-topics-site-with-dai)
