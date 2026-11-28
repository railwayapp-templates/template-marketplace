# Deploy EmailFlare API on Railway

Transactional email API and dashboard, sending via your Cloudflare account

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/emailflare-api)

## About

EmailFlare is a transactional email API with an admin dashboard. Your apps POST to one endpoint, and EmailFlare sends through the Cloudflare Email Sending API using your own Cloudflare account. The dashboard covers sending domains, reusable templates, scoped API keys, send logs, suppressions, mailing lists with one-click unsubscribe, and a Test Mailbox.

This template runs EmailFlare's API product in one container on a single volume. Caddy serves the dashboard and proxies the API, the Node.js server handles sending, and an embedded SQLite database (mesahub) keeps your domains, keys, templates and logs on the `/data` volume.

The image is built from EmailFlare's current code (trunk commit `cf31f33`, November 2026) and pinned to that build, so a redeploy never pulls a surprise upgrade.

There are no required inputs. The admin password and session secret are generated for you. Cloudflare credentials are optional at deploy time: without them you can already create test API keys and send with them, and those messages land in the Test Mailbox instead of being delivered. Add your Cloudflare token whenever you are ready to send for real.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| EmailFlare | `ghcr.io/hmseeb/emailflare-railway-api:cf31f33-r3` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Caddy serves the dashboard and API on. |
| `NODE_ENV` | production | Run in production mode. |
| `ADMIN_TOKEN` | (secret) | Password for the admin dashboard. Copy it from this variable to log in. |
| `MESAHUB_URL` | mh://local/emailflare | Embedded SQLite database stored on the /data volume. |
| `CF_API_TOKEN` | (secret) | Cloudflare API token with Account > Email Sending (Edit) and Zone > Email Routing (Edit). Needed for live sends and domain setup. Guide: https://emailflare.dev/cloudflare-token |
| `CF_ACCOUNT_ID` | - | Your Cloudflare account ID. Needed for live sends. |
| `SESSION_SECRET` | (secret) | Signs dashboard session cookies. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/emailflare-api)
