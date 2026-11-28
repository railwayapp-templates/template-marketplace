# Deploy Roundcube | (Just Updated) Self-Hosted Webmail Client for Any IMAP/SMTP Server, Sessions Survive Redeploys on Railway

Roundcube webmail client: read and send mail over IMAP/SMTP, self-host

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/roundcube-or-just-updated-self-hosted-we)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields. Roundcube, the open-source browser webmail client, comes up with a login page that asks which IMAP server to sign in to, a volume that keeps its database and its session-encryption key across redeploys, and a public HTTPS address. It holds no mailbox of its own: you bring the mail server, it brings the webmail. The contract below lists every address, variable name and one script that logs in to a mailbox and opens the inbox.

Roundcube here is the official `roundcube/roundcubemail` Apache image, version 1.7.5, with the Elastic skin and the `archive` and `zipdownload` plugins. It speaks IMAP to read and SMTP to send, so it works with any mail host: Dovecot, Gmail, Fastmail, Mailcow, Stalwart, Mailu, your own server.

This template runs one service from a wrapper image pinned by digest. The wrapper makes Apache listen on Railway's injected `PORT`, marks requests that arrived over the edge's HTTPS as secure so session cookies carry the `Secure` flag, and keeps Roundcube's SQLite database and a generated 24-character session key on the single volume mounted at `/var/roundcube/db`. The mount is write-tested at every boot, so a volume the app cannot write fails the deploy instead of losing every setting silently.

The login page shows a free-text Server field. Type the IMAP host (`imap.example.com`, or `host:port`, or `ssl://host:993`). Outgoing mail goes through the same host on port 587 with STARTTLS, using the login's own username and password. To pin the mail server for everyone instead, add the optional variables `ROUNDCUBEMAIL_DEFAULT_HOST` (and `ROUNDCUBEMAIL_DEFAULT_PORT`, default 143), and `ROUNDCUBEMAIL_SMTP_SERVER` (and `ROUNDCUBEMAIL_SMTP_PORT`, default 587), then redeploy.

Roundcube stores per-user preferences, contacts and identities in SQLite. Mail itself stays on your mail server. The IP-address check on sessions is switched off because Railway's edge address changes between requests and would log users out at random.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the `roundcube` service's generated domain)
- Private URL: `http://roundcube.railway.internal:8080`
- Credentials: the mailbox login you bring, `IMAP_USER` and `IMAP_PASSWORD`; the template generates no secret of its own and needs none
- Auth: a form login. `GET /?_task=login` returns a `_token` field and a session cookie; `POST /?_task=login` with `_token`, `_task=login`, `_action=login`, `_host` (the IMAP host, `IMAP_HOST`), `_user`, `_pass` answers 302 and sets the session on success and 401 on a wrong password
- Health: `GET /` returns 200 without authentication (the login page)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| roundcube | `ghcr.io/bon5co/roundcube-railway:latest@sha256:5266595e61e8c317646d12014f0aa6fe3bbff30a3b00ca52184431e171b24a3f` | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/roundcube/db`

**Category:** Other

[View on Railway →](https://railway.com/deploy/roundcube-or-just-updated-self-hosted-we)
