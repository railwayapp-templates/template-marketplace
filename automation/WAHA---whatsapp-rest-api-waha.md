# Deploy WAHA on Railway

WhatsApp REST API for your apps, with webhooks. A Twilio alternative.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/whatsapp-rest-api-waha)

## About

![WAHA logo](https://raw.githubusercontent.com/devlikeapro/waha/HEAD/logo.png)

WAHA (WhatsApp HTTP API) gives your apps a REST API for WhatsApp, with **7,600+ GitHub stars**: send text, media and buttons, receive messages through webhooks, and manage sessions from a dashboard. Twilio charges $0.005 per WhatsApp message on top of Meta's fees — WAHA on Railway runs for a few dollars a month with no per-message charges, and since v2026.6 every former Plus feature, including unlimited sessions, is free.

---

A WhatsApp integration needs a process that stays connected 24/7, persistent session storage so you don't rescan the QR code after every restart, HTTPS for webhooks, and protection for an API that can send messages as you. Run on a laptop, it drops whenever the machine sleeps.

On Railway, WAHA stays online with its sessions on a volume, `WAHA_RESTART_ALL_SESSIONS` reconnects them on boot, and every endpoint requires the generated `X-Api-Key`. The dashboard and Swagger docs have their own generated passwords.

**WAHA is unofficial.** It runs on WhatsApp Web, isn't affiliated with WhatsApp or Meta, and accounts can be restricted for automation or spam-like sending. For regulated or high-volume business messaging, use the official WhatsApp Business Platform instead.

Typical cost: **~$3–8/month** on Railway, depending on the engine (the browser-based `WEBJS` engine uses more memory than `NOWEB`). Twilio adds $0.005 per message plus Meta's fees of around $0.0034 per utility or authentication template.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| WAHA | `devlikeapro/waha` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `WAHA_API_KEY` | (secret) | API key required on every request (X-Api-Key header). Generated. |
| `WAHA_BASE_URL` | - | Base URL WAHA uses to build media links (private network). |
| `WAHA_PRINT_QR` | False | Also print the login QR code to the logs (use the dashboard instead). |
| `WAHA_LOG_LEVEL` | info | How much WAHA writes to the logs. |
| `WAHA_LOG_FORMAT` | JSON | Log style; JSON is easiest to search in Railway. |
| `WAHA_MEDIA_STORAGE` | LOCAL | Where received media is stored (LOCAL, S3 or POSTGRESQL). |
| `WHATSAPP_FILES_FOLDER` | /app/.media | Scratch folder for media conversion. |
| `WAHA_DASHBOARD_ENABLED` | True | Enable the web dashboard at /dashboard. |
| `WHATSAPP_START_SESSION` | default | Session started automatically on boot. |
| `WAHA_DASHBOARD_PASSWORD` | (secret) | Dashboard password. Generated. |
| `WAHA_DASHBOARD_USERNAME` | (secret) | Dashboard username. |
| `WHATSAPP_DEFAULT_ENGINE` | WEBJS | WhatsApp engine: WEBJS (browser) or NOWEB (lighter). |
| `WHATSAPP_FILES_LIFETIME` | 0 | Seconds to keep downloaded media (0 = keep). |
| `WHATSAPP_SWAGGER_ENABLED` | True | Enable the Swagger API docs. |
| `WAHA_LOCAL_STORE_BASE_DIR` | /local/.sessions | Folder on the volume where sessions are stored. |
| `WAHA_RESTART_ALL_SESSIONS` | True | Restart all sessions when the container starts. |
| `WHATSAPP_SWAGGER_PASSWORD` | (secret) | Swagger docs password. Generated. |
| `WHATSAPP_SWAGGER_USERNAME` | (secret) | Swagger docs username. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/local`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/whatsapp-rest-api-waha)
