# Deploy Mailpit | (Just Updated) Email Testing SMTP Server with REST API, Login Preset, Data Survives Redeploys on Railway

Mailpit email testing server: SMTP inbox, web UI and REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mailpit-or-just-updated-email-testing-sm)

## About

**Built for an LLM agent to deploy and use.** There is no setup page to open: the web UI and SMTP logins are created from generated passwords on first boot, and the contract below lists every address, variable name and one script that sends a message through the REST API and reads it back.

Mailpit is an open source email testing server. Your application sends mail to its SMTP port instead of a real provider, and every message lands in a web inbox and a REST API, with HTML and text bodies, headers, attachments, link checks and search. It is a single Go binary that idles at under 10 MB of memory.

This template runs one service: the official `axllent/mailpit` v1.33.0 image, pinned by digest, with a volume on `/data`. The volume holds the SQLite message store, so the inbox survives redeploys. The web UI and REST API share one port and sit behind HTTP Basic auth as the user `admin`. The SMTP listener (port 1025) requires a login as the user `mailpit`. Both passwords are generated per deploy.

The SMTP port is reachable on Railway's private network only (`mailpit.railway.internal:1025`), which is where test mail comes from: services in the same project. It is not exposed to the internet, because Railway cannot give one service both an HTTP healthcheck and a public TCP proxy. The start command moves the web UI from Mailpit's default port 8025 to Railway's injected `PORT` so the healthcheck and the public domain reach it, and keeps the newest 5000 messages.

### Agent contract

- Public URL: `MAILPIT_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). The web UI is at `/`, the REST API under `/api/v1/`.
- Private URLs: web and API `http://mailpit.railway.internal:8080` (`MAILPIT_PRIVATE_URL`); SMTP `mailpit.railway.internal` port `1025`, plain text with login, ready-made as `MAILPIT_SMTP_URL` (`smtp://mailpit:PASSWORD@mailpit.railway.internal:1025`).
- Credentials: `MAILPIT_UI_PASSWORD` (user `admin`, web UI and API) and `MAILPIT_SMTP_PASSWORD` (user `mailpit`, SMTP).
- Auth: the API takes HTTP Basic auth (`curl -u admin:$MAILPIT_UI_PASSWORD`). SMTP uses AUTH PLAIN or LOGIN with `mailpit` and the SMTP password; set the client to "no TLS" or "STARTTLS optional", since the private network is the transport.
- Health: `GET /livez` returns 200 without credentials.
- API: `GET /api/v1/messages`, `GET /api/v1/message/{id}`, `GET /api/v1/search?query=...`, `POST /api/v1/send`, `DELETE /api/v1/messages`.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mailpit | `axllent/mailpit:v1.33.0@sha256:9b3a463be15354c0f0eba91697d80e3e0d8a5623ef0e627cacc836bc17fd5231` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MAILPIT_UI_PASSWORD` | (secret) |
| `MAILPIT_SMTP_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'export MP_UI_BIND_ADDR="0.0.0.0:${PORT:-8080}" MP_SMTP_BIND_ADDR=0.0.0.0:1025 MP_DATABASE=/data/mailpit.db MP_MAX_MESSAGES=5000 MP_SMTP_AUTH_ALLOW_INSECURE=true MP_UI_AUTH="admin:$MAILPIT_UI_PASSWORD" MP_SMTP_AUTH="mailpit:$MAILPIT_SMTP_PASSWORD"; echo "[boot] data dir owner=$(stat -c %u:%g /data) ui=$MP_UI_BIND_ADDR smtp=$MP_SMTP_BIND_ADDR"; exec /mailpit'`
- **Healthcheck:** `/livez`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mailpit-or-just-updated-email-testing-sm)
