# Deploy Otter Wiki — Private Wiki on Railway

Private Markdown wiki with Git history, attachments and persistent storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/otter-wiki-private-wiki)

## About

Otter Wiki is a Markdown wiki with a web editor, Git-backed page history and file attachments. This independent template provides a private starting configuration for personal notes, project documentation and small-team knowledge bases. It deploys the upstream application with one service, one persistent volume and an initial administrator.

Enter your administrator email when deploying. Railway generates a unique 64-character password for the new installation. The administrator is created before the web server starts; public registration is disabled and pages, edits and attachments require an approved account.

The volume mounted at `/app-data` holds the SQLite database, settings, Git repository and attachments. Keep it attached when redeploying. The container image is pinned to Otter Wiki 2.27.0 and an immutable digest. A native readiness check runs at `/-/healthz`, and public HTTPS routes to port 8080.

This is a single-instance deployment. Hosting and storage are charged under your Railway plan. The template does not configure automatic backups or a monthly spending cap.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| otterwiki-railway | [Peinne/otterwiki-railway-template](https://github.com/Peinne/otterwiki-railway-template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Application port. Keep 8080 and route the Railway HTTPS domain to this port. |
| `ROBOTS_TXT` | disallow | Ask compliant crawlers not to index the wiki. Authentication still protects private content. |
| `READ_ACCESS` | APPROVED | APPROVED requires an approved account to read pages. Keep this value for a private wiki. |
| `WRITE_ACCESS` | APPROVED | APPROVED restricts page editing to approved accounts. |
| `AUTO_APPROVAL` | false | Keep false so new accounts are not approved automatically. |
| `NGINX_MAX_UPLOAD` | 16M | Maximum upload request body size. Keep 16M for the initial deployment. |
| `ATTACHMENT_ACCESS` | APPROVED | APPROVED requires an approved account to download attachments. |
| `DISABLE_REGISTRATION` | true | Keep true to disable public self-registration. Manage users as administrator. |
| `BOOTSTRAP_ADMIN_EMAIL` | - | Required: your administrator email for first login. No address is supplied. Remove this setup variable after login and persistence checks. |
| `SESSION_COOKIE_SECURE` | true | Keep true for Railway HTTPS so the session cookie is sent only over HTTPS. |
| `BOOTSTRAP_ADMIN_PASSWORD` | (secret) | Railway generates a unique 64-character password. Retrieve and store it privately, then remove this setup variable after login and persistence checks. |

## Configuration

- **Healthcheck:** `/-/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app-data`

**Category:** CMS · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/otter-wiki-private-wiki)
