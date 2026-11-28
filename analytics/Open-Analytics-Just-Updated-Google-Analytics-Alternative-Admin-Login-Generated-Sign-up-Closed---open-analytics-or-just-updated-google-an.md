# Deploy Open Analytics | (Just Updated) Google Analytics Alternative, Admin Login Generated, Sign-up Closed on Railway

Open Analytics self-hosted web analytics, Google Analytics alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-analytics-or-just-updated-google-an)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin login is generated, public sign-up is closed from the first request, and every database lives on a volume. Open Analytics is open-source, privacy-friendly web analytics, a self-hosted Google Analytics alternative with pageviews, sessions, custom events, conversions, web vitals, a live realtime view and a REST API.

This template runs eleven services. Four are public: **web** (the dashboard), **api** (the REST and sign-in API), **collector** (event ingest, the address a tracked page sends to) and **realtime** (the live feed). Seven are private: **gateway** (the query gateway), **worker** (sessionizing and rollups), **migrate** (the one-shot schema job), **postgres** (accounts, sites and settings, on a volume at `/var/lib/postgresql`), **clickhouse** (events, on a volume at `/var/lib/clickhouse`), **valkeyq** (the durable queue, on a volume at `/data`) and **valkeyr** (the realtime cache, on a volume at `/data`). The Open Analytics v0.8.0 images are pinned by digest, and so are the wrappers.

**What the wrappers fix.** Upstream signs its internal tokens and encrypts its credentials with keys you are expected to generate and distribute by hand, and has no variable that creates the first admin. The wrappers derive each signing key from a per-purpose generated seed (`OA_QUERY_SEED`, `OA_REALTIME_SEED`, `OA_KEYRING_SEED`), wait for the schema job before starting, create the admin from `ADMIN_EMAIL` and `ADMIN_PASSWORD` before the API listens, and run nginx in front of the public node services so the client address is the first `X-Forwarded-For` hop. Sign-up is closed: `POST /api/auth/sign-up/email` answers 403.

Measured on a Railway control deploy of this template: a sign-up from outside answers 403, a write without a session answers 401, the generated admin signs in, a wrong password answers 401, a site is created, a pageview sent to the collector is accepted with 202 and the overview read on the API shows it.

**Using it.** Open the `web` domain and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD` from the `api` service variables. `ADMIN_EMAIL` is `admin@` followed by the web domain. Create a site, then put the tracking snippet it shows on your pages; it sends to the `collector` domain. An agent can do the same through the API below. Redeploys keep the same login, because the admin is only created when the database has no user, and the data is on the volumes.

### Agent contract

- Public URL: `https://WEB_PUBLIC_DOMAIN` (dashboard, the `web` service), `https://API_PUBLIC_DOMAIN` (REST and sign-in, the `api` service), `https://COLLECTOR_PUBLIC_DOMAIN` (ingest, the `collector` service); each is the `RAILWAY_PUBLIC_DOMAIN` of that service
- Private URL: `http://api.railway.internal:8080` and `http://collector.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `api` service are the admin login, given as plain text
- Auth: `POST /api/auth/sign-in/email` on the api domain with a JSON body `{"email":"...","password":"..."}` and an `Origin` header equal to the web URL returns a session cookie; send the cookie and the same `Origin` on every call. Without it a read or write answers 401. Sign-up is closed (`POST /api/auth/sign-up/email` answers 403). Event ingest, `POST /v1/events` on the collector, is public by design, because a tracked page sends it, and is keyed by the site's public tracking token.
- Health: `GET /health` on the api domain returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| valkeyq | `ghcr.io/bon5co/openanalytics-railway-valkey-queue:latest@sha256:3dd36b327f9efa200715dd774b06d9e78bfa3667e6de40bba212dd61b65f0eb7` | Database |
| postgres | `postgres:17.10-alpine` | Database |
| api | `ghcr.io/bon5co/openanalytics-railway-api:latest@sha256:e72d1bc501956684b053e538359f19a43f27c2df8ffd3b0d96321a97ead7e80a` | Web service |
| collector | `ghcr.io/bon5co/openanalytics-railway-collector:latest@sha256:fee76d9b7365d6747bd8f1aa7bd464f0b1fce9e0c64e2d72beeff0d5c6737858` | Web service |
| valkeyr | `ghcr.io/bon5co/openanalytics-railway-valkey-realtime:latest@sha256:f65fc443035e8f57f4e88a23dcf3293311a8cb01856a07423754eb58d2481d0c` | Database |
| worker | `ghcr.io/bon5co/openanalytics-railway-worker:latest@sha256:7109be697ccaed69d419b70ec51e24ba19b1bf866bf49d0b6f7ea36b63a02f10` | Worker |
| migrate | `ghcr.io/bon5co/openanalytics-railway-migrate:latest@sha256:0d1473a3581d4833dc97a44305386e54b3bca32ee0aaeef82c52b322e4c39b75` | Worker |
| realtime | `ghcr.io/bon5co/openanalytics-railway-realtime:latest@sha256:8f258a1b16ad929fbe20bcc105dccadbba9c6e4d1c65414b7d5c41fca9eabc2f` | Web service |
| gateway | `ghcr.io/bon5co/openanalytics-railway-gateway:latest@sha256:166c6010713c9ce830eab386a9f52582583ad230f5f7160063cd43ab763866ca` | Worker |
| clickhouse | `ghcr.io/bon5co/openanalytics-railway-clickhouse:latest@sha256:9907d740c06fa0427d608964f2b8d14066702e1488bca04ca13de30ab713cc8f` | Database |
| web | `ghcr.io/bon5co/openanalytics-railway-web:latest@sha256:668f1d803019e0eae7e82ade03218f289b560bbc36531cfe8492b48f1df5d492` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `VALKEY_PASSWORD` | valkeyq | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `AUTH_SECRET` | api | (secret) |
| `ADMIN_PASSWORD` | api | (secret) |
| `TRIAL_IDENTITY_SECRET` | api | (secret) |
| `CREDENTIAL_SOURCE_SECRET` | api | (secret) |
| `ANONYMOUS_IDENTITY_SECRET` | collector | (secret) |
| `VALKEY_PASSWORD` | valkeyr | (secret) |
| `ANONYMOUS_IDENTITY_SECRET` | worker | (secret) |
| `CLICKHOUSE_INGEST_PASSWORD` | worker | (secret) |
| `CLICKHOUSE_MAINTENANCE_PASSWORD` | worker | (secret) |
| `CLICKHOUSE_MIGRATION_PASSWORD` | migrate | (secret) |
| `CLICKHOUSE_READ_PASSWORD` | gateway | (secret) |
| `CLICKHOUSE_READ_PASSWORD` | clickhouse | (secret) |
| `CLICKHOUSE_INGEST_PASSWORD` | clickhouse | (secret) |
| `CLICKHOUSE_MIGRATION_PASSWORD` | clickhouse | (secret) |
| `CLICKHOUSE_MAINTENANCE_PASSWORD` | clickhouse | (secret) |

## Configuration

- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/clickhouse`
- **Healthcheck:** `/login`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/open-analytics-or-just-updated-google-an)
