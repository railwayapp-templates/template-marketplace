# Deploy Poste.io | (Just Updated) Self-Hosted Mail Server with Webmail, Admin Preset, Data Survives Redeploys on Railway

Poste.io mail server: SMTP, IMAP, webmail, spam filter and REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/posteio-or-just-updated-self-hosted-mail)

## About

**Built for an LLM agent to deploy and use.** There is no install wizard to open: the admin account is created from a generated password on first boot, and the contract below lists every address, variable name and one script that creates a mailbox over the REST API, sends a message through SMTP submission, reads it back over IMAP and removes the mailbox.

Poste.io is an open source, all-in-one mail server. One container runs the SMTP server (Haraka), the IMAP server (Dovecot), the Rspamd spam filter, a webmail client, an admin panel and a REST API for domains and mailboxes. This listing packages the free edition, 2.5.22, with the install wizard answered for you.

This template runs one service: Poste.io 2.5.22 in a wrapper image, pinned by digest, with a volume on `/data`. The volume holds mail, mailbox and domain data, the admin account and the server configuration, so everything survives redeploys. The admin user is `admin@` plus your service's public domain, and its password is generated per deploy.

The wrapper image does four things: it serves the web interface as plain HTTP on Railway's injected `PORT` (the Railway edge terminates TLS), it answers the install wizard once from variables, it turns ClamAV off (it alone needs over a gigabyte of memory; Rspamd stays on), and it stops the `p0f` fingerprinting service, which needs a network capability Railway does not grant and otherwise restarts every second and floods the logs. It also flattens the upstream image into one layer, because Railway's runtime ignores the file deletions in the upstream layers: deleted Pro-only files reappear, the admin panel fails to compile and the database schema is never created.

Mail protocols are reachable on Railway's private network only: SMTP on 25 and submission on 587, IMAP on 143. Railway cannot give one service both an HTTP healthcheck and a public TCP proxy, so this template serves webmail, the admin panel and the API publicly and keeps mail ports for services in the same project. Outbound connections to port 25 on the internet timed out in a test from this project, so treat this deployment as the mail server for your own apps and agents inside the project, not as an internet-facing mail host.

### Agent contract

- Public URL: `POSTE_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). Webmail at `/webmail/`, admin panel at `/admin/`, REST API under `/admin/api/v1`.
- Private URLs: web, admin and API `POSTE_PRIVATE_URL` (`http://poste.railway.internal:8080`); mail host `POSTE_MAIL_HOST` (`poste.railway.internal`) with SMTP on 25, submission on 587 (login required, STARTTLS) and IMAP on 143 (login required, STARTTLS).
- Credentials: `POSTE_ADMIN_EMAIL` and `POSTE_ADMIN_PASSWORD` for the admin panel and the API. Each mailbox you create has its own address and password.
- Auth: the API takes HTTP Basic auth (`curl -u "$POSTE_ADMIN_EMAIL:$POSTE_ADMIN_PASSWORD"`). SMTP submission and IMAP use the mailbox address and password; the server certificate is self-signed, so clients connect with `--ssl-reqd -k` or skip verification.
- Health: `GET /webmail/` returns 200 without credentials. `GET /admin/api/v1/domains` returns 401 without credentials.
- API: `GET /admin/api/v1/domains`, `GET` and `POST /admin/api/v1/boxes` (JSON `name`, `email`, `passwordPlaintext`, `superAdmin`), `DELETE /admin/api/v1/boxes/{email}`.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| poste | `ghcr.io/bon5co/poste:2.5.22@sha256:bcc2b36908497684d108d9e726941502ca5964004512448474c5f974888a5a59` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `POSTE_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/webmail/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/posteio-or-just-updated-self-hosted-mail)
