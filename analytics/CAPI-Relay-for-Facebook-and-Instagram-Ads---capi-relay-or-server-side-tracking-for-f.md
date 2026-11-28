# Deploy CAPI Relay for Facebook and Instagram Ads on Railway

Consent-first server-side Conversions API for your Pixel, GDPR-ready

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/capi-relay-or-server-side-tracking-for-f)

## About

CAPI Relay is an open-source, consent-first relay for the Meta Conversions API. Your website and backend send conversion events to it; it hashes customer data, deduplicates events against your browser Pixel with a shared event ID, and delivers them to Facebook and Instagram ads with automatic retries. Nothing is sent without consent.

The template deploys two services: the relay, a small Node.js app with a single dependency, and a Postgres database holding a short-lived delivery queue, connected over the private network. You paste your dataset (Pixel) ID and a Conversions API access token from Events Manager (no Meta app review needed) and list the websites allowed to send events. Railway generates the dashboard password and the API key. Then add a custom domain such as t.yourshop.com so the browser sends the Pixel's first-party cookies to the relay, add the two-line snippet to your site, connect it to your cookie banner, and watch deliveries in the built-in dashboard at /admin.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| CAPI Relay | [jean82290/capi-relay](https://github.com/jean82290/capi-relay) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | CAPI Relay | 8080 | Port the relay listens on. Matches the public domain port. |
| `API_KEY` | CAPI Relay | (secret) | Bearer key for POST /v1/events (server-to-server events). Generated automatically. |
| `DATABASE_URL` | CAPI Relay | - | Postgres queue for retries. Set automatically, do not change. |
| `META_PIXEL_ID` | CAPI Relay | - | Dataset (Pixel) ID. Meta Events Manager > your dataset > Settings. |
| `ADMIN_PASSWORD` | CAPI Relay | (secret) | Password for the /admin dashboard (any username). Generated automatically. |
| `RETENTION_DAYS` | CAPI Relay | 7 | Days before stored events are deleted (1-90). Keep it short for GDPR. |
| `ALLOWED_ORIGINS` | CAPI Relay | - | Your website address(es), comma-separated, e.g. https://myshop.com, https://www.myshop.com |
| `REQUIRE_CONSENT` | CAPI Relay | true | Only send events when the visitor gave consent. Keep true in the EU/UK. |
| `META_ACCESS_TOKEN` | CAPI Relay | (secret) | Conversions API token. Events Manager > dataset > Settings > Conversions API > Generate access token. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/capi-relay-or-server-side-tracking-for-f)
