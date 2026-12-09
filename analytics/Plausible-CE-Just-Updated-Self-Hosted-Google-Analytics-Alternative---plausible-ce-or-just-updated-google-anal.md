# Deploy Plausible CE | (Just Updated) Self Hosted Google Analytics Alternative on Railway

Self hosted Plausible analytics with Postgres, ClickHouse, owner seeded.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/plausible-ce-or-just-updated-google-anal)

## About

Plausible Community Edition is a lightweight, privacy-first, self hosted web analytics platform and an open source alternative to Google Analytics: no cookies, no personal data collection, a single script tag, and a dashboard your team can read without training. This template deploys Plausible CE on the v3 line together with PostgreSQL and ClickHouse, and, unlike a stock deploy, it seeds your owner account before the public URL ever serves a request. The deploy form has no fields to fill.

Plausible CE is an Elixir and Phoenix application backed by two databases: PostgreSQL for accounts, sites and settings, and ClickHouse for the event stream that powers the dashboards. Hosting it means running all three services, wiring the connection strings, keeping a durable disk under each datastore, and running the schema migrations on every upgrade. This template runs three services: **plausible**, the wrapper image `ghcr.io/bon5co/plausible-railway:v3`, which follows upstream's rolling v3 tag and is rebuilt weekly; **postgres**, `postgres:19-alpine`, with a volume at `/var/lib/postgresql`; and **clickhouse**, `clickhouse/clickhouse-server:24.12-alpine`, with a volume at `/var/lib/clickhouse`. ClickHouse stays on 24.12 because that is the line Plausible's own compose file runs.

It also means dealing with first launch. A stock Plausible image starts with an empty user table, and while that is true Plausible deliberately opens registration to whoever arrives first: the guard that would normally close sign-ups is bypassed during first launch, so `DISABLE_REGISTRATION` does not help. On a public URL the first stranger who loads `/register` gets the owner account, and the deployer is locked out for good, because Plausible's password recovery is an emailed link and a fresh deployment has no mail server.

This template removes that window. Migrations run, the owner account and its team are created, and only then is the HTTP port opened, so the very first request the public URL serves already redirects `/register` to `/login`. The owner password is re-applied on every boot, which makes a redeploy a working password reset, the recovery path a self hosted analytics instance otherwise does not have. The image follows one major line, so an upgrade never crosses to v4 on its own.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `plausible` service)
- Private URL: `http://plausible.railway.internal:8080`
- Credentials: the variables `PLAUSIBLE_ADMIN_EMAIL` and `PLAUSIBLE_ADMIN_PASSWORD` on the `plausible` service
- Auth: a session login. `GET /login` returns the hidden `_csrf_token` input, then `POST /login` with `_csrf_token`, `email` and `password` answers 302 and sets the session cookie. Every form write carries the cookie and a fresh `_csrf_token`. The Stats API takes `Authorization: Bearer KEY`, where the key is created under `/settings/api-keys`
- Health: `GET /api/health` returns 200 with `postgres`, `clickhouse` and `sessions` reported `ok`
- Events: `POST /api/event` takes a JSON body with `name`, `url` and `domain` and answers 202. A site created seconds ago is not yet known to this endpoint: for about 30 seconds its events answer 202 and are silently dropped, so retry until the Stats API counts one
- Refusals: creating a site with no session and no token is refused, `write without key: 403`; a stranger's POST to the registration route is refused, `public signup: 404`, and `GET /register` redirects to `/login`; the Stats API without a key answers `stats without key: 401`

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:19-alpine` | Database |
| plausible | `ghcr.io/bon5co/plausible-railway:v3` | Web service |
| clickhouse | `clickhouse/clickhouse-server:24.12-alpine` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `SECRET_KEY_BASE` | plausible | (secret) |
| `PLAUSIBLE_ADMIN_PASSWORD` | plausible | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/clickhouse`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/plausible-ce-or-just-updated-google-anal)
