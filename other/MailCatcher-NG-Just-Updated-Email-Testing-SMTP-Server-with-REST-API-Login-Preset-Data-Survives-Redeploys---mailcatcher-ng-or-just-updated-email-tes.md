# Deploy MailCatcher NG | (Just Updated) Email Testing SMTP Server with REST API, Login Preset, Data Survives Redeploys on Railway

MailCatcher NG email testing: SMTP inbox, web UI and REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mailcatcher-ng-or-just-updated-email-tes)

## About

**Built for an LLM agent to deploy and use.** There is no setup page to open: the web UI login is created from a generated password on first boot, and the contract below lists every address, variable name and one script that sends a message over SMTP, reads it back through the REST API, pulls the one-time code out of it and cleans up.

MailCatcher NG is an open source email testing server. Your application sends mail to its SMTP port instead of a real provider, and every message lands in a web inbox and a REST API with HTML and text bodies, headers and attachments. Its plugin API finds messages by search and extracts verification codes, magic links and password reset tokens, which is what an automated test or an agent needs.

This template runs one service: MailCatcher NG 1.7.0 in a small wrapper image, pinned by digest, with a volume on `/data`. The volume holds the SQLite message store, so the inbox survives redeploys. MailCatcher has no login of its own, so a Caddy reverse proxy in the same container puts HTTP Basic auth in front of the web UI and REST API as the user `admin`; only `/healthz` is open. The password is generated per deploy.

The wrapper also fixes a crash in MailCatcher NG 1.7.0: any unrecognised SMTP command, such as a port scan or a client probing `VRFY`, raised an `ArgumentError` and killed the whole process. The container now answers `500 Unknown command` and keeps running.

The SMTP listener (port 1025, no login) is reachable on Railway's private network only (`mailcatcher.railway.internal:1025`), which is where test mail comes from: services in the same project. It is not exposed to the internet, because Railway cannot give one service both an HTTP healthcheck and a public TCP proxy. The web UI is served on Railway's injected `PORT`, and the newest 5000 messages are kept.

### Agent contract

- Public URL: `MAILCATCHER_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). The web UI is at `/`, the REST API at `/messages` and under `/plugin/`.
- Private URLs: web and API `http://mailcatcher.railway.internal:8080` (`MAILCATCHER_PRIVATE_URL`); SMTP host `MAILCATCHER_SMTP_HOST` (`mailcatcher.railway.internal`), port `1025`, plain text, no login.
- Credentials: `MAILCATCHER_UI_PASSWORD` (user `admin`, web UI and API). SMTP needs none.
- Auth: the API takes HTTP Basic auth (`curl -u admin:$MAILCATCHER_UI_PASSWORD`). SMTP clients connect with TLS off.
- Health: `GET /healthz` returns 200 without credentials.
- API: `GET /messages`, `POST /plugin/search?query=...`, `GET /plugin/message/{id}/tokens`, `DELETE /plugin/messages`.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mailcatcher | `ghcr.io/bon5co/mailcatcher:1.7.0@sha256:16e8adde1009d4877b6c13cca7fb677f82f225bbafb921adc41cdbd7ccb323af` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MAILCATCHER_UI_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mailcatcher-ng-or-just-updated-email-tes)
