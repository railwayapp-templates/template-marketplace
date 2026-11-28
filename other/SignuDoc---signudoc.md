# Deploy SignuDoc on Railway

Self-hosted, open-source DocuSign alternative for sending and signing PDFs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/signudoc)

## About

SignuDoc is an open-source, self-hosted alternative to DocuSign. You upload PDFs, place fields for signers, send signing invitations by email, and track every envelope through to completion. Finished documents are sealed with a PAdES signature, so any later change shows. Each one comes with a hash-chained audit trail and a certificate of completion.

SignuDoc is a Next.js app that runs on Node.js 24, with Postgres as its database. This template deploys the app from GitHub alongside a Postgres service. It attaches a volume for stored PDFs and generates the auth secret and a setup token automatically. Database migrations run before each deploy. Email is sent through Resend, so you'll need a Resend API key. Once the deploy finishes, follow the first-time setup steps below to claim your install.

### First-Time Setup (Do This Right After Deploying)

A new SignuDoc install belongs to whoever sets it up first. This template protects yours with a secret setup token, and you'll need that token to get in.

1. In Railway, open the **SignuDoc** service, go to the **Variables** tab, and copy the value of `SETUP_TOKEN`.
2. Open your SignuDoc URL. It takes you to the `/setup` page.
3. Paste the setup token when asked.
4. Name your organization, enter a support email address, and create your account. That account becomes the administrator.
5. Under **Settings → Organization**, enter a "Send email from" address at your domain, then add the DNS records SignuDoc shows. Email from that address won't be delivered until the domain is verified.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| signudoc | [NYLLON-SOFTWARE/signudoc](https://github.com/NYLLON-SOFTWARE/signudoc) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | signudoc | 3000 | Port the app listens on. Must match the public domain's target port. Leave as is. |
| `APP_URL` | signudoc | - | The site's public address, used in links, emails and sign-in callbacks. Change it only if you add a custom domain. |
| `SETUP_TOKEN` | signudoc | (secret) | The first-run setup page asks for this, so nobody else can claim your install. Copy it from the Variables tab when you first open the site. |
| `DATABASE_URL` | signudoc | - | Connection string for this template's Postgres service. Filled in automatically, leave as is. |
| `RESEND_API_KEY` | signudoc | (secret) | API key from resend.com, used to send signing invitations and completed documents. Required for email. |
| `STORAGE_DRIVER` | signudoc | local | Where PDFs are stored. "local" keeps them on the attached volume. Leave as is. |
| `STORAGE_LOCAL_DIR` | signudoc | /data | Folder for stored PDFs. Must match the volume's mount path. Leave as is. |
| `BETTER_AUTH_SECRET` | signudoc | (secret) | Secret for sign-in sessions and for encrypting the PDF seal key. Generated automatically. Never change it after setup. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL

[View on Railway →](https://railway.com/deploy/signudoc)
