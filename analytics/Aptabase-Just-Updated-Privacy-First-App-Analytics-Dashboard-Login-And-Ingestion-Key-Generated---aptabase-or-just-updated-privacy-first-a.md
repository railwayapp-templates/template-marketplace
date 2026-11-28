# Deploy Aptabase | (Just Updated) Privacy-First App Analytics, Dashboard Login And Ingestion Key Generated on Railway

Aptabase self-hosted app analytics, privacy-first, Postgres + ClickHouse

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/aptabase-or-just-updated-privacy-first-a)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the session secret, the ingestion key and the database passwords are generated, the dashboard owner and one app are created before the web server starts, and public sign-up is closed, so nobody can register on a fresh instance. Aptabase is the open-source, privacy-first analytics service for mobile, desktop and web apps: event ingestion with an SDK key, a dashboard, and no cookies or personal data collected.

This template runs three services: **aptabase**, the official `ghcr.io/aptabase/aptabase` image (the ASP.NET server plus the React dashboard) pinned by digest through a thin wrapper, with a volume at `/root/.aspnet` that holds the data-protection keys so dashboard sessions survive a redeploy; **database**, a PostgreSQL 16 instance with a volume at `/var/lib/postgresql` that holds users and apps; and **clickhouse**, a ClickHouse server with a volume at `/var/lib/clickhouse` that holds every event. One public domain serves the dashboard and the ingestion API. The server migrates both databases on boot, so allow a few minutes before the first request answers.

**What the wrapper fixes.** The stock image starts with no user and no app, signs people in only by an emailed magic link, leaves `/api/_auth/register` open to anyone, and answers HTTP 200 with an error body to an event that carries no `App-Key`, which a client cannot tell from success. The wrapper puts nginx on the injected `PORT` (Railway's healthcheck and edge dial it), creates the owner account from `ADMIN_EMAIL` and one app whose ingestion key is `APTABASE_APP_KEY` before it opens the port, answers 401 to an event with no `App-Key`, and answers 403 to sign-up. It also switches the console log to plain text: upstream's JSON console format reaches Railway's log viewer with an empty message, and the sign-in link is only ever logged. Not reproduced on a Railway control of an incumbent listing.

**Using it.** Send events with `POST /api/v0/event` (one) or `/api/v0/events` (a batch) and the header `App-Key: $APTABASE_APP_KEY`; point any Aptabase SDK at `https://RAILWAY_PUBLIC_DOMAIN` as its self-hosted host. To open the dashboard, enter `ADMIN_EMAIL` (default `admin@example.com`) on the sign-in page: no mail is sent, so read the sign-in link from the `aptabase` service's deploy log (`Sending email to ... with template 'SignIn'`) and open it. To change the owner address add an `ADMIN_EMAIL` variable on the `aptabase` service; to send the link by email add the SMTP variables from the upstream documentation. Everything is stored in PostgreSQL, ClickHouse and the volumes, so redeploys keep it.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `aptabase` service)
- Private URL: `http://aptabase.railway.internal:8080`
- Credentials: the variables `APTABASE_APP_KEY` (the ingestion key, `A-SH-` plus 10 digits) and `AUTH_SECRET` on the `aptabase` service; add an `ADMIN_EMAIL` variable to change the dashboard owner address (default `admin@example.com`, not a template variable)
- Auth: send the header `App-Key: $APTABASE_APP_KEY` on every call under `/api/v0/`; the dashboard has no password, it signs in by a link that is written to the `aptabase` deploy log. An event with a wrong or unknown key is answered 200 with an error body by upstream, so confirm ingestion in the dashboard rather than by the status code alone
- Health: `GET /healthz` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| aptabase | `ghcr.io/bon5co/aptabase-railway:main-61d4c01@sha256:a43cfb5b74d690f77762f1981ce61cc8fae675d88cd870886627200557fc8819` | Web service |
| database | `postgres:16-alpine@sha256:1d5b02d3a9941fbd52437db4107f8c52d6297dac553ca1e5c299ebb3756b4857` | Database |
| clickhouse | `clickhouse/clickhouse-server:26.8.36.3-alpine@sha256:f5443f9ffa48f0154cdd50cab39fed732201762574a27f04f1f564bbba81832d` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `AUTH_SECRET` | aptabase | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.aspnet`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'export CLICKHOUSE_USER=aptabase CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT=1; exec /entrypoint.sh'`
- **Volume:** `/var/lib/clickhouse`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/aptabase-or-just-updated-privacy-first-a)
