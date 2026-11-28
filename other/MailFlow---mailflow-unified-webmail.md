# Deploy MailFlow on Railway

One inbox for Gmail, Outlook and every IMAP account. Shift alternative.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mailflow-unified-webmail)

## About

![MailFlow self-hosted unified webmail showing several IMAP accounts merged into one inbox in the default dark theme](https://raw.githubusercontent.com/maathimself/mailflow/main/media/mailflow-ss-default.png)

Deploy MailFlow on Railway and read every IMAP account you own in one unified inbox: Gmail, Outlook, Fastmail, iCloud and your own domain. MailFlow is an open-source webmail client under AGPL-3.0 with **720+ GitHub stars** and ten releases in the last month alone. Shift's Advanced plan costs $149/year; self-hosting MailFlow costs a few dollars a month, and the database holding your accounts and settings runs in your own project.

---

A self-hosted webmail client normally means wiring up a reverse proxy, a Node.js process, a database, TLS, secrets and backups on a server you then have to patch. One wrong proxy header and WebSocket notifications or session cookies silently stop working.

Railway handles that for you. The template creates all three services, links them with private hostnames, issues an HTTPS domain for the frontend and generates the session secret, the encryption key and the Postgres password. The backend is preset to trust the Railway edge and Caddy as proxies, so secure cookies and real-time new-mail toasts work from the first sign-in.

**Register your admin account right away.** The first account created on a fresh MailFlow instance becomes the administrator and open registration then closes to invite-only. Open the domain and sign up as soon as the deploy finishes so nobody else claims it. MailFlow is a client, not a mail server: your messages stay on your existing providers, and you still need their IMAP and SMTP access.

Typical cost: **about $5 to $10/month** on Railway for the three services, depending on how many accounts you sync. Shift Advanced is $149/year per user. MailFlow is free for personal use; businesses are asked, but not required, to buy a $100/year license to support development.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| frontend | `ghcr.io/onepush-dev/mailflow-frontend:4.5.1` | Web service |
| postgres | `postgres:16-alpine` | Database |
| backend | `ghcr.io/onepush-dev/mailflow-backend:4.5.1` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `BACKEND_HOST` | frontend | - | Private hostname of the backend service that Caddy proxies /api and WebSocket traffic to |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated Postgres superuser password |
| `APP_URL` | backend | - | Public HTTPS address of the frontend, used for CORS, WebSocket origin checks and links; update it if you add a custom domain |
| `DB_HOST` | backend | - | Private hostname of the bundled Postgres service |
| `DB_PASSWORD` | backend | (secret) | Password for the bundled Postgres, referenced from that service |
| `FRONTEND_URL` | backend | - | Same public frontend address as APP_URL |
| `ENCRYPTION_KEY` | backend | - | Generated 64-hex key that encrypts stored mail passwords and OAuth tokens; never change it after accounts are added |
| `SESSION_SECRET` | backend | (secret) | Generated secret that signs session cookies (at least 32 characters) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/api/health`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mailflow-unified-webmail)
