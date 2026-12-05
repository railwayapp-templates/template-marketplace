# Deploy OpenWA on Railway

Self-hosted WhatsApp API gateway with dashboard, webhooks and API keys.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openwa)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/openwa?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=openwa)

[OpenWA](https://github.com/rmyndharis/OpenWA) is a free, open-source WhatsApp API gateway. You link a WhatsApp number by scanning a QR code, then send and receive messages over a REST API, webhooks and a WebSocket, and manage it all from a built-in dashboard. This template runs OpenWA 0.35.0 on Railway as one service with a generated admin key and a volume that keeps your sessions across redeploys.

This is a community template, not made or supported by the OpenWA project. OpenWA is not affiliated with WhatsApp or Meta.

The API and the dashboard run in the same container, on the same domain. Nothing else is needed: the database is SQLite on the volume.

**Sign in:** open your Railway domain and sign in with `API_MASTER_KEY`, which the template generates. Find it in the service's **Variables** tab. The same key works as the `X-API-Key` header for the API. It is set on the first boot only; to rotate it, create a new admin key in the dashboard and revoke the old one.

**Link a number:** in the dashboard create a session, start it, and scan the QR code with WhatsApp on your phone (**Linked devices**). The session is stored on the volume and reconnects by itself after a redeploy.

**Pick the engine for your plan:** `ENGINE_TYPE` decides how sessions connect.

- `baileys` (default) speaks the WhatsApp protocol directly with no browser. The whole service stayed near 200 MB with one session, so it fits a 0.5 GB plan, but WhatsApp detects it more easily.
- `whatsapp-web.js` drives a real headless Chromium, which looks like normal WhatsApp Web traffic. One session brought the service to about 600 MB in our test, so it needs a plan with 1 GB or more, and roughly 400 MB for each extra session. OpenWA 0.32 never reached a QR code on this engine after WhatsApp Web changed its login page ([upstream #2161](https://github.com/rmyndharis/OpenWA/issues/2161)); 0.33 fixed it, and a new session on 0.35 reaches the QR code again in our test.

**Know the risk:** OpenWA uses reverse-engineered WhatsApp clients, not Meta's official Cloud API. WhatsApp can restrict or ban numbers that use them, more readily from datacenter addresses like Railway's and when messaging people who never wrote to you. Use a number you can afford to lose, message people who expect it, and read the [risk guide](https://github.com/rmyndharis/OpenWA/blob/main/docs/16-risk-management.md) first.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenWA | [two-workspaces/openwa](https://github.com/two-workspaces/openwa) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 2785 | Port the API and dashboard listen on. |
| `BASE_URL` | - | Public URL of this service. Wired automatically. |
| `ENGINE_TYPE` | baileys | baileys speaks the WhatsApp protocol directly (about 30 MB per session, fits 0.5 GB). whatsapp-web.js runs a headless Chromium per session (about 400 MB each, 1 GB or more), but in OpenWA 0.32 it never shows a QR code because of a WhatsApp Web change (upstream #2161). |
| `API_KEY_PEPPER` | (secret) | Server-side secret mixed into stored API-key hashes. Never change or remove it: every key, the admin key included, stops working. |
| `API_MASTER_KEY` | - | Admin API key, set on first boot. Sign in to the dashboard with it and send it as the X-API-Key header. Changing it later has no effect: create a new admin key in the dashboard instead. |
| `TRUSTED_PROXIES` | 100.64.0.0/10 | Railway's edge network, so per-key IP allowlists and rate limits see the real client IP. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Bots · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/openwa)
