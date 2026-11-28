# Deploy Grovs | (Just Updated) Firebase Dynamic Links Alternative, Deep Linking, Sign-up Closed on Railway

Grovs deep linking and attribution platform, Branch alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grovs-or-just-updated-firebase-dynamic-l)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin login, the OAuth client, the encryption keys and the database passwords are generated, the admin user is created before the API is reachable, public sign-up is closed, and the API refuses every request without a token. Grovs is an open-source deep linking, attribution and referral platform, the self-hosted alternative to Branch and the retired Firebase Dynamic Links, with no S3 bucket and no custom domain to set up.

This template runs five services: **app**, the Grovs API with its five background worker queues (Grovs 3.0.1, Community Edition), public on port 8080 with a healthcheck at `/healthz` and a volume at `/app/storage` for uploads; **dashboard**, the Next.js admin dashboard, public on port 8080; **db**, PostgreSQL 16 with a volume at `/var/lib/postgresql`; **redis**, Redis 7 for the job queues and cache with a volume at `/data`; and **clickhouse**, ClickHouse 25.3 for link and event analytics with a volume at `/var/lib/clickhouse`. Each runs from a thin wrapper image over the pinned upstream image, pinned by tag and digest.

**What the wrapper fixes.** Upstream's self-host guide is a compose stack that needs an S3 bucket for uploads and a wildcard custom domain, because Grovs picks what to serve from the first label of the Host header (`api.`, `sdk.`, `go.`, one per project). Railway gives one generated domain per service. The wrapper runs the migration, the API, the five Sidekiq queues and a small gateway in the one `app` service, because Railway allows one volume per service and the uploads must be shared by all of them. The gateway sets the `api.` or `sdk.` label itself on the Railway domain, uploads are kept on the volume instead of S3, every address is derived from the service's own public domain, and the volume is handed to the right owner before the processes start. The first install creates the databases, the schema and the admin user, and takes a few minutes; the gateway answers `/healthz` while it runs. Redeploys keep the secrets, the database, the analytics and the uploads.

**Using it.** Open the `dashboard` domain and sign in with `BOOTSTRAP_ADMIN_EMAIL` and `BOOTSTRAP_ADMIN_PASSWORD` from the `app` service. An agent requests a token from the `app` domain with the OAuth password grant and sends it as a bearer token to the API. Email sending is off; set SMTP variables on the `app` service for invitations and resets. The Railway domain serves the API and the dashboard; links on your own domain need a wildcard domain pointed at the `app` service, which is an option, not a requirement.

**License.** Grovs is dual licensed: the core is under the MIT License and the `ee/` directory (segments, push, journeys, SSO and more) needs a subscription. The image this template runs has no `ee/` directory, so everything it runs is MIT.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` variable of the `app` service (the API); the dashboard is on the `dashboard` service domain
- Private URL: `http://app.railway.internal:8080`
- Credentials: the variables `BOOTSTRAP_ADMIN_EMAIL`, `BOOTSTRAP_ADMIN_PASSWORD`, `OAUTH_CLIENT_UID` and `OAUTH_CLIENT_SECRET` on the `app` service
- Auth: request a token with `POST /oauth/token` (JSON body `grant_type` password, `email`, `password`, `client_id`, `client_secret`) and send `Authorization: Bearer` plus the returned `access_token`; every `/api/v1` route answers 401 without it
- Health: `GET /up` returns 200 without credentials once the API is running (`GET /healthz` answers 200 earlier, while the first migration runs)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `ghcr.io/bon5co/grovs-railway-redis:3.0.1@sha256:edfd08eea25812e7a3f334f7e2f665a0d6b27dbb820ad21414f94930e8090aff` | Database |
| clickhouse | `ghcr.io/bon5co/grovs-railway-clickhouse:3.0.1@sha256:f1460a82db3cf585e16173f7f7295a33e60ad833d61edfa740d5cfe26d741965` | Database |
| app | `ghcr.io/bon5co/grovs-railway-app:3.0.1@sha256:5fb15556c5cc31ac5b67394e6024ed3a01b0f7afc9469b27cd2e551ec8793124` | Web service |
| dashboard | `ghcr.io/bon5co/grovs-railway-dashboard:3.0.1@sha256:f25a9a309f109b8c2f38871d5ca4a812bac2e72c271661cd6d57212220242043` | Web service |
| db | `ghcr.io/bon5co/grovs-railway-db:3.0.1@sha256:f255236bc724ec057747f0c5e838bd1e1a3d2ed604c530753086dd17e83ff29d` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | redis | (secret) |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) |
| `ADMIN_API_KEY` | app | (secret) |
| `REDIS_PASSWORD` | app | (secret) |
| `SECRET_KEY_BASE` | app | (secret) |
| `POSTGRES_PASSWORD` | app | (secret) |
| `CLICKHOUSE_PASSWORD` | app | (secret) |
| `DIAGNOSTICS_API_KEY` | app | (secret) |
| `OAUTH_CLIENT_SECRET` | app | (secret) |
| `TRUSTED_PROXY_SECRET` | app | (secret) |
| `BOOTSTRAP_ADMIN_PASSWORD` | app | (secret) |
| `OAUTH_CLIENT_SECRET` | dashboard | (secret) |
| `TRUSTED_PROXY_SECRET` | dashboard | (secret) |
| `POSTGRES_PASSWORD` | db | (secret) |

## Configuration

- **Volume:** `/data`
- **Volume:** `/var/lib/clickhouse`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`
- **Healthcheck:** `/login`
- **Volume:** `/var/lib/postgresql`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/grovs-or-just-updated-firebase-dynamic-l)
