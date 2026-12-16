# Deploy SocialReins on Railway

Open-source social media scheduler, inbox and MCP server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/socialreins)

## About

SocialReins is an open-source (AGPL-3.0) social media manager. Schedule posts to Facebook, Instagram, Threads, LinkedIn, Bluesky, X, TikTok, YouTube and Pinterest, keep approvals, comments and DMs in one place, and drive it all from a REST API or an MCP server for AI assistants. Free to self-host, with no per-seat bill.

This template runs three services: Postgres for the data, brain (the Rust API and publishing engine) and web (the Next.js app). They start from public release images (v0.5.0), so there is no build step. Brain keeps uploaded media on a volume and encrypts the tokens of connected accounts with a key generated for you. You are asked for one value: your email. It becomes the server's first admin and can create the first account while sign-up is closed.

Web is the only public address. It passes brain's API, sign-in, MCP and webhook paths on to brain over Railway's private network, so sign-in works on the default up.railway.app address with nothing to set up. A custom domain is optional: add it to web, then set BRAIN_URL on web and BRAIN_URL and WEB_URL on brain to it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| brain | `ghcr.io/socialreins/brain:v0.5.0` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| web | `ghcr.io/socialreins/web:v0.5.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | brain | 8080 | Brain's port on the private network. Web reaches it here. Leave as it is. |
| `WEB_URL` | brain | - | The one public address, the same as web. Brain is served on it too, so leave this as it is. |
| `MAIL_LOG` | brain | true | true writes sign-in links to brain's log until you set RESEND_API_KEY or SMTP_URL. Remove it once mail works. |
| `SMTP_URL` | brain | - | Alternative to Resend, for example smtps://user:pass@smtp.example.com. Needs MAIL_FROM. |
| `BRAIN_URL` | brain | - | The one public address, the same as web. Web passes brain's paths on to brain, so sign-in works without a second domain. |
| `MAIL_FROM` | brain | - | The From address for mail, for example SocialReins <login@example.com>. Needed with RESEND_API_KEY or SMTP_URL. |
| `OWNER_EMAIL` | brain | - | Your email. With sign-up closed, this is the address that can create the first account. |
| `TRUST_PROXY` | brain | true | Railway sets X-Forwarded-For, so the rate limit sees the real client. Leave true. |
| `DATABASE_URL` | brain | - | Brain's database. Filled in from the Postgres service. |
| `ENCRYPTION_KEY` | brain | - | Encrypts connected accounts' tokens. Generated for you. Back it up with the database: losing it means reconnecting every account. |
| `RESEND_API_KEY` | brain | (secret) | Resend API key for sign-in and notification mail. Needs MAIL_FROM. Leave empty to use SMTP_URL or the log. |
| `TERMS_REQUIRED` | brain | false | A private install does not ask people to accept the hosted service's Terms and Privacy Policy. Set true to ask. |
| `PUBLISH_DRAIN_SECONDS` | brain | 1860 | How long brain waits for posts that are publishing when it stops (31 minutes, the longest a post may run). |
| `REGISTRATION_DISABLED` | brain | true | true closes sign-up: only OWNER_EMAIL and invited emails can create an account. |
| `POSTGRES_DB` | Postgres | railway | Default database created when the image starts. |
| `DATABASE_URL` | Postgres | - | URL brain uses to connect to this database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to the database. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to the database. Generated for you. |
| `BRAIN_URL` | web | - | This address. Web serves brain on it too, so sign-in needs no second domain. |
| `BRAIN_PROXY_URL` | web | - | Brain on the private network. Leave as it is. |

## Configuration

- **Healthcheck:** `/health`
- **Volume:** `/var/lib/brain/media`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation

[View on Railway →](https://railway.com/deploy/socialreins)
