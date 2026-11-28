# Deploy It's a Plan v1 Issue Tracker with AI Agents (Community) on Railway

Self-hosted Linear alternative where AI agents work issues as teammates.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/its-a-plan-v1-issue-tracker-with-ai-agen)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/its-a-plan-v1-issue-tracker-with-ai-agen?referralCode=20H68q)

It's a Plan is an open-source (AGPL-3.0), self-hosted issue tracker in the spirit of Linear and Plane, where AI agents join projects as members and work on issues next to people. This community template runs the Community edition 1.10.0 from the project's published images, with Postgres, a Railway Bucket and one public URL that works without a custom domain.

Upstream runs four processes (api, web app, worker, Telegram bot) beside Postgres and an S3 store. Self-hosting it means migrations with a database dump before each upgrade, a bucket for attachments, mail, and a session cookie the web app and the api must share. Railway's generated `*.up.railway.app` hostnames are on the Public Suffix List, so an api and a web app on two of them cannot share that cookie, which is why other setups ask for a domain of your own. This template puts a small Caddy gateway in front instead: web app and api share one origin, with the api under `/api`, a layout upstream supports. Sign-in works on the generated domain as soon as the deploy is green. Secrets are generated, no input is required, and only the gateway is public.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Telegram Bot | `ghcr.io/croffasia/itsaplan-bot:1.10.0@sha256:d0ab66c7454d003064ea455299db740746f6c6a53edcb375429881c88aad5780` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Gateway | [baranberkay96/itsaplan-railway](https://github.com/baranberkay96/itsaplan-railway) (branch: main) (root: /services/gateway) | Web service |
| API | `ghcr.io/croffasia/itsaplan-api:1.10.0@sha256:9f53d060db6594b2e51bc224183e8e8c60e544a1fd65dcd451c053568c642753` | Database |
| Web | `ghcr.io/croffasia/itsaplan-web:1.10.0@sha256:be213d6861f66ac68320db2a1481c050bc811a740d558f5ebde576b34f78b289` | Worker |
| Worker | `ghcr.io/croffasia/itsaplan-worker:1.10.0@sha256:840650f1dc8cec4d82cf8cdc6fa5cd43aa82df1fc9a9f9213358e3c33688aed0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NODE_ENV` | Telegram Bot | production | Runtime mode. Keep production. |
| `DATABASE_URL` | Telegram Bot | - | Postgres connection string (private network). |
| `APP_ENCRYPTION_KEY` | Telegram Bot | - | Same key as the API (decrypts the bot token set in god mode). |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot; It's a Plan keeps all its tables here. |
| `DATABASE_URL` | Postgres | - | Private connection string used by API, Worker and Telegram Bot. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated at deploy (letters only, safe in URLs). Changing it later needs ALTER USER too. |
| `PORT` | Gateway | 8080 | Port Caddy listens on (public domain target; Railway health-checks /_gateway/health here). |
| `API_URL` | Gateway | - | Public URL of the api: a path on the same host, routed by this gateway. Keep it as APP_URL plus /api. |
| `APP_URL` | Gateway | - | Public origin of It's a Plan; API and Web read it from here. After adding a custom domain to this service, set https://{your-domain} and deploy. |
| `GATEWAY_CADDY_IMAGE` | Gateway | caddy:2.11.9-alpine@sha256:0bbb055bda6793c999bde78b1b5ce3e89f829fb031af2cf50056ea1246559fee | Caddy image this service's Docker build starts FROM (passed as a build argument). Pinned by tag and digest. |
| `ITSAPLAN_API_UPSTREAM` | Gateway | - | API service on the private network (host:port) for /api/* and the OAuth discovery documents. |
| `ITSAPLAN_WEB_UPSTREAM` | Gateway | - | Web service on the private network (host:port) for every other path. |
| `PORT` | API | 3000 | Port Railway health-checks (GET / answers status ok). Must equal API_PORT. |
| `API_URL` | API | - | Public api URL (auth handler, OAuth issuer, MCP resource, email links). Set on Gateway. |
| `APP_URL` | API | - | Public web origin (CORS, cookies, passkeys, email links). Set on Gateway. |
| `API_PORT` | API | - | Port the api listens on. |
| `NODE_ENV` | API | production | Runtime mode. Keep production (secure cookies). |
| `S3_BUCKET` | API | - | Bucket name used by the S3 API. |
| `S3_REGION` | API | - | Bucket region for request signing. |
| `BACKUP_DIR` | API | /backups | Where the database dump taken before each upgrade's migrations is written (this service's volume). |
| `EMAIL_FROM` | API | - | Optional. Default From address for instance mail; the From field in god mode wins. Resend needs a verified sender. |
| `S3_ENDPOINT` | API | - | Railway Bucket S3 endpoint for attachments. |
| `DATABASE_URL` | API | - | Postgres connection string (private network). |
| `CLIENT_IP_HEADER` | API | x-real-ip | Header with the client address for the sign-in rate limit; Railway's edge sets X-Real-IP and the Gateway passes it on. |
| `S3_ACCESS_KEY_ID` | API | - | Bucket access key. |
| `APP_ENCRYPTION_KEY` | API | - | Encrypts stored credentials (AI, mail, Telegram, Git) at rest; generated at deploy. Changing it makes them unreadable. |
| `BETTER_AUTH_SECRET` | API | (secret) | Signs sessions and tokens; generated at deploy. Changing it signs everyone out. |
| `SSRF_ALLOWED_HOSTS` | API | - | Optional. Comma-separated private hostnames the api and worker may reach (e.g. a self-hosted Git server). |
| `S3_FORCE_PATH_STYLE` | API | false | false = virtual-hosted URLs, as Railway Buckets use. Set true only for a bucket whose Credentials tab says path-style. |
| `S3_SECRET_ACCESS_KEY` | API | (secret) | Bucket secret key. |
| `BACKUP_RETENTION_DAYS` | API | 30 | Days a pre-migration dump is kept; older ones are deleted at the next start. |
| `SKIP_PRE_MIGRATION_BACKUP` | API | - | Optional. 1 = apply migrations without the dump (only if you back up Postgres another way). |
| `PORT` | Web | 3001 | Port the Next.js server listens on (Railway health-checks /login here; the Gateway proxies to it). |
| `API_URL` | Web | - | Public api URL the browser calls, read at startup (set on Gateway). |
| `HOSTNAME` | Web | 0.0.0.0 | Bind address of the Next.js server (upstream default). |
| `NODE_ENV` | Web | production | Runtime mode. Keep production. |
| `TERMS_URL` | Web | - | Optional. Terms of service URL shown on the sign-in screens. Empty hides the notice. |
| `PRIVACY_URL` | Web | - | Optional. Privacy policy URL shown on the sign-in screens (Google sign-in needs one). Empty hides the notice. |
| `SERVICE_URL_API` | Web | - | API on the private network; the web server streams avatars and attachments (/media) from it. |
| `NODE_ENV` | Worker | production | Runtime mode. Keep production. |
| `S3_BUCKET` | Worker | - | Same bucket as the API. |
| `S3_REGION` | Worker | - | Same bucket as the API. |
| `EMAIL_FROM` | Worker | - | Same default From address as the API (notification email). |
| `S3_ENDPOINT` | Worker | - | Same bucket as the API (imported attachments). |
| `DATABASE_URL` | Worker | - | Postgres connection string (private network). |
| `S3_ACCESS_KEY_ID` | Worker | - | Same bucket as the API. |
| `APP_ENCRYPTION_KEY` | Worker | - | Same key as the API (decrypts the stored mail and Telegram credentials). |
| `SSRF_ALLOWED_HOSTS` | Worker | - | Same list as the API (webhook delivery). |
| `TELEMETRY_DISABLED` | Worker | - | Optional. Upstream sends one anonymous usage snapshot a day (TELEMETRY.md); 1 turns it off. |
| `S3_FORCE_PATH_STYLE` | Worker | - | Same setting as the API. |
| `S3_SECRET_ACCESS_KEY` | Worker | (secret) | Same bucket as the API. |

## Configuration

- **Start command:** `/bin/sh -c 'bun run packages/db/src/wait-for-migrations.ts || echo "[railway] could not check the database migrations, starting anyway" >&2; exec bun run apps/bot/src/index.ts'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/_gateway/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'i=1; until bun run packages/db/src/migrate.ts; do if [ "$i" -ge 20 ]; then echo "[railway] migrations failed 20 times, giving up (see the errors above)" >&2; exit 1; fi; echo "[railway] migration attempt $i failed (Postgres still starting?), retrying in 10 s" >&2; i=$((i+1)); sleep 10; done; exec bun run apps/api/src/index.ts'`
- **Healthcheck:** `/`
- **Volume:** `/backups`
- **Healthcheck:** `/login`
- **Start command:** `/bin/sh -c 'bun run packages/db/src/wait-for-migrations.ts || echo "[railway] could not check the database migrations, starting anyway" >&2; exec bun run apps/worker/src/index.ts'`

**Category:** Other · **Tags:** itsaplan, issue-tracker, project-management, kanban, linear-alternative · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/its-a-plan-v1-issue-tracker-with-ai-agen)
