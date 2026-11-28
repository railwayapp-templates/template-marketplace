# Deploy Gotify | (Just Updated) Push Notification Server with REST API, Admin Login Preset, Data Survives Redeploys on Railway

Gotify push notification server with REST API and WebSocket stream

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gotify-or-just-updated-push-notification)

## About

**Built for an LLM agent to deploy and use.** There is no setup page to open: the admin account is created from a generated password on first boot, and the contract below lists every address, variable name and one script that creates an application token and sends a message.

Gotify is an open source, self-hosted push notification server. Scripts, CI jobs and AI agents send messages to it over a REST API, and clients (the web UI, the Android app, or any WebSocket listener) receive them in real time. It is a simple HTTP server with a SQLite database, so it idles at a few megabytes of memory.

This template runs one service: the official `gotify/server` 3.1.1 image, pinned by digest, with a volume on `/app/data`. The volume holds the SQLite database (users, applications, tokens, messages), uploaded application images and plugins, so they survive redeploys.

The start command sets the admin user to `admin` with the password in `GOTIFY_DEFAULTUSER_PASS`, turns public registration off, and moves Gotify's fixed port 80 to Railway's injected `PORT` so the healthcheck and the public domain reach it. Gotify applies the default user only while its database is empty, so changing the password variable later does not change the password; change it in the web UI instead. Registration is off, so nobody else can create an account on the public URL.

### Agent contract

- Public URL: `GOTIFY_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). The web UI is at `/`, the REST API at the same origin.
- Private URL: `http://gotify.railway.internal:8080`, exposed as `GOTIFY_PRIVATE_URL`.
- Credentials: `GOTIFY_DEFAULTUSER_PASS` (password of the user `admin`).
- Auth: management calls use HTTP Basic auth as `admin`. Sending a message uses an application token, passed as the `X-Gotify-Key` header (or `?token=`), created by `POST /application`. Reading a live stream uses a client token created by `POST /client`, passed on `GET /stream` as `X-Gotify-Key`.
- Health: `GET /health` returns 200 `{"health":"green","database":"green"}` without credentials.
- API: `POST /application`, `GET /application`, `POST /message`, `GET /message`, `POST /client`, `GET /stream` (WebSocket), `GET /current/user`.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gotify | `gotify/server:3.1.1@sha256:44fc5bbd1c0618878e33073d38c2c13126b48f245c3fe12236b1da48eb203b86` | Web service |

## Configuration

- **Start command:** `/bin/sh -c 'export GOTIFY_SERVER_PORT="${PORT:-8080}" GOTIFY_DEFAULTUSER_NAME=admin GOTIFY_REGISTRATION=false; echo "[boot] data dir owner=$(stat -c %u:%g /app/data) listen=$GOTIFY_SERVER_PORT"; exec ./gotify-app'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/gotify-or-just-updated-push-notification)
