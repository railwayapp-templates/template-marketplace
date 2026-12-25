# Deploy Rakazo on Railway

Rakazo with private Linux computers, memory, and scheduled routines

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/microsoft-edge-1)

## About

Rakazo 0.40 runs persistent AI teammates with conversations, routines and a Linux computer. This template deploys Web, API, Worker, PostgreSQL, a private Homes bucket and a Computer service based on the official Rakazo Computer image. Bubblewrap separates the computer’s processes, files and network. Railway generates a private service credential at installation. The deployment requires no Railway API token or external computer provider.

Web serves HTTPS and forwards requests to the private API. The API migrates PostgreSQL and creates the first owner account. Worker handles background jobs and starts after the API reports readiness. Keep Web, API, Worker and PostgreSQL running. Computer serves Rakazo’s browser, terminal and desktop sessions over the project’s private network. The PostgreSQL volume stores account, conversation and job state. The Homes bucket stores files and workspace backups. API, Worker and Computer build from the dedicated release branch. The upstream images are pinned by digest.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Web | `ghcr.io/elie222/rakazo/app@sha256:9a12299a900ce8ea9cd6460a2a963c90be9b9fc0c77b3f7e68ff0373f2985b22` | Web service |
| API | [XavTo/rakazo-railway](https://github.com/XavTo/rakazo-railway) (branch: rakazo-0.40-bubblewrap) (root: /bubblewrap/app) | Worker |
| Computer | [XavTo/rakazo-railway](https://github.com/XavTo/rakazo-railway) (branch: rakazo-0.40-bubblewrap) (root: /bubblewrap/computer) | Worker |
| Worker | [XavTo/rakazo-railway](https://github.com/XavTo/rakazo-railway) (branch: rakazo-0.40-bubblewrap) (root: /bubblewrap/app) | Worker |
| Postgres | `postgres@sha256:ecbbbb0453093dc78b6b392958709fe7a7c631c1e860f0123ef4938c2c5246ea` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Web | 5173 | Internal HTTP port used by the Railway health probe. |
| `API_URL` | Web | - | Public HTTPS origin for browser API requests. |
| `RAKAZO_HOST` | Web | - | Public hostname served by the web UI. |
| `API_PROXY_TARGET` | Web | - | Private route to the API. Do not assign a public API domain. |
| `SCREEN_PROXY_SECRET` | Web | (secret) | Shared API and web secret for screen sessions. Keep private. |
| `RAKAZO_ALLOWED_HOSTS` | Web | healthcheck.railway.app | Accept Railway health probes alongside the public hostname. |
| `PORT` | API | 3100 | Internal HTTP port used by the Railway health probe. |
| `API_URL` | API | - | Public HTTPS origin for browser API requests. |
| `API_HOST` | API | 0.0.0.0 | Listen on the container network so the private web proxy can connect. |
| `DATA_DIR` | API | /data | Writable local staging directory. Durable homes use the private bucket. |
| `WEB_ORIGIN` | API | - | Browser origin allowed to initiate authenticated requests. |
| `OWNER_EMAIL` | API | - | Enter your email for the initial verified owner account. Public signup stays closed. |
| `DATABASE_URL` | API | - | Private PostgreSQL runtime connection with row-level security. |
| `AGENT_RUNTIME` | API | pi | Use the Pi agent runtime included in this release. |
| `WAKEUP_DRIVER` | API | graphile | Use the PostgreSQL-backed Graphile job queue. |
| `ENCRYPTION_KEY` | API | - | Generated 32-byte key. Back it up separately before storing any data. |
| `OWNER_PASSWORD` | API | (secret) | Generated initial password. Change it in account settings after signing in. |
| `BETTER_AUTH_URL` | API | - | Authentication callback origin. Update with WEB_ORIGIN when changing domains. |
| `SANDBOX_IDLE_MS` | API | 600000 | Request a stop after this many milliseconds without computer activity. Verify that a save completed before maintenance. |
| `SIGNUPS_ENABLED` | API | false | Keep false to prevent public registration on every API restart. |
| `SANDBOX_PROVIDER` | API | docker | Use the Rakazo supervisor protocol over Railway private networking. |
| `BETTER_AUTH_SECRET` | API | (secret) | Generated session signing secret. Keep it stable across redeployments. |
| `CONTENT_ENCRYPTION` | API | on | Encrypt supported application content at rest. Leave enabled. |
| `BUBBLEWRAP_COMPUTER` | API | true | Export and restore Computer files through the private Homes bucket. |
| `SCREEN_PROXY_SECRET` | API | (secret) | Shared API and web secret for screen sessions. Keep private. |
| `COMPUTER_DEFAULT_MODE` | API | dedicated | Create a separate workspace for each agent. |
| `OBJECT_STORAGE_BUCKET` | API | - | S3 name of the dedicated workspace bucket. |
| `OBJECT_STORAGE_REGION` | API | - | Use the region supplied by the bucket for request signing. |
| `DATABASE_MIGRATION_URL` | API | - | Privileged database login for migrations. Keep out of the worker. |
| `SANDBOX_SUPERVISOR_URL` | API | - | Private address of the Bubblewrap supervisor. |
| `OBJECT_STORAGE_ENDPOINT` | API | - | HTTPS storage endpoint supplied by Railway. |
| `HOME_STORAGE_COMPRESSION` | API | zstd | Use compressed full snapshots and reuse unchanged revisions. |
| `HOME_STORAGE_INCREMENTAL` | API | false | Store full snapshots. |
| `SANDBOX_SUPERVISOR_TOKEN` | API | (secret) | Generated credential for API and Worker only. |
| `OBJECT_STORAGE_PATH_STYLE` | API | true | Send the bucket name in the S3 request path. |
| `OBJECT_STORAGE_ACCESS_KEY_ID` | API | - | Access ID supplied by the private Homes bucket. |
| `SANDBOX_MAX_COMPUTERS_PER_USER` | API | (secret) | Limit each installation user to one computer. |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | API | (secret) | Private S3 signing key. Keep it out of the computer. |
| `PORT` | Computer | 7091 | Private supervisor port. |
| `BUBBLEWRAP_HTTPS_HOSTS` | Computer | example.com,www.iana.org | Allow HTTPS CONNECT to these exact DNS names on port 443. Separate additional site and asset hosts with commas. |
| `SANDBOX_SUPERVISOR_TOKEN` | Computer | (secret) | Generated internal supervisor credential. This value stays outside the computer namespace. |
| `API_URL` | Worker | - | Public HTTPS origin for browser API requests. |
| `DATA_DIR` | Worker | /data | Writable local staging directory. Durable homes use the private bucket. |
| `READY_URL` | Worker | - | Private readiness endpoint checked before the worker starts. |
| `WEB_ORIGIN` | Worker | - | Browser origin allowed to initiate authenticated requests. |
| `DATABASE_URL` | Worker | - | Private PostgreSQL runtime connection with row-level security. |
| `AGENT_RUNTIME` | Worker | pi | Use the Pi agent runtime included in this release. |
| `WAKEUP_DRIVER` | Worker | graphile | Use the PostgreSQL-backed Graphile job queue. |
| `ENCRYPTION_KEY` | Worker | - | Shared application content encryption key from API. |
| `SANDBOX_IDLE_MS` | Worker | 600000 | Request a stop after this many milliseconds without computer activity. Verify that a save completed before maintenance. |
| `SIGNUPS_ENABLED` | Worker | false | Keep false to prevent public registration on every API restart. |
| `SANDBOX_PROVIDER` | Worker | docker | Use the Rakazo supervisor protocol over Railway private networking. |
| `CONTENT_ENCRYPTION` | Worker | on | Encrypt supported application content at rest. Leave enabled. |
| `BUBBLEWRAP_COMPUTER` | Worker | true | Export and restore Computer files through the private Homes bucket. |
| `COMPUTER_DEFAULT_MODE` | Worker | dedicated | Create a separate workspace for each agent. |
| `OBJECT_STORAGE_BUCKET` | Worker | - | S3 name of the dedicated workspace bucket. |
| `OBJECT_STORAGE_REGION` | Worker | - | Use the region supplied by the bucket for request signing. |
| `SANDBOX_SUPERVISOR_URL` | Worker | - | Private address of the Bubblewrap supervisor. |
| `OBJECT_STORAGE_ENDPOINT` | Worker | - | HTTPS storage endpoint supplied by Railway. |
| `HOME_STORAGE_COMPRESSION` | Worker | zstd | Use compressed full snapshots and reuse unchanged revisions. |
| `HOME_STORAGE_INCREMENTAL` | Worker | false | Store full snapshots. |
| `SANDBOX_SUPERVISOR_TOKEN` | Worker | (secret) | Generated credential for API and Worker only. |
| `OBJECT_STORAGE_PATH_STYLE` | Worker | true | Send the bucket name in the S3 request path. |
| `OBJECT_STORAGE_ACCESS_KEY_ID` | Worker | - | Access ID supplied by the private Homes bucket. |
| `SANDBOX_MAX_COMPUTERS_PER_USER` | Worker | (secret) | Limit each installation user to one computer. |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | Worker | (secret) | Private S3 signing key. Keep it out of the computer. |
| `POSTGRES_DB` | Postgres | rakazo | Dedicated database name shared by the two connection strings. |
| `APP_PASSWORD` | Postgres | (secret) | Generated password for the runtime login created by migrations. |
| `POSTGRES_USER` | Postgres | (secret) | Initial PostgreSQL administrator used only for setup and migration. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database owner password. Changing it requires SQL rotation. |

## Configuration

- **Start command:** `/bin/sh -ec 'cd /app/apps/web && exec node_modules/.bin/vite preview --host 0.0.0.0 --port 5173'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -ec 'cd /app/apps/api && node dist/cli/migrate-database.js && unset DATABASE_MIGRATION_URL && node dist/cli/bootstrap-owner.js && unset OWNER_PASSWORD && exec node --enable-source-maps dist/index.js'`
- **Healthcheck:** `/ready`
- **Start command:** `/bin/sh -ec 'cd /app/apps/worker && for i in $(seq 1 90); do if node -e "fetch(process.env.READY_URL).then(r=>process.exit(r.ok?0:1))"; then exec node --enable-source-maps dist/index.js; fi; sleep 3; done; exit 1'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** JavaScript, Python

[View on Railway →](https://railway.com/deploy/microsoft-edge-1)
