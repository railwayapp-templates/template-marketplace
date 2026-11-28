# Deploy Duplicati | (Just Updated) Self-Hosted Encrypted Backup Server, Backup to S3, SFTP, B2, REST API, Login Generated on Railway

Duplicati backup server, encrypted backups to S3, SFTP, B2, REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/duplicati-or-just-updated-self-hosted-en)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the web login and the settings encryption key are generated, the server cannot start without them, and the settings database lives on a volume. Duplicati is a self-hosted backup server with a web UI and a REST API that encrypts, deduplicates and compresses backups and uploads them to S3, Backblaze B2, SFTP, WebDAV, Google Drive and dozens of other destinations, an open-source alternative to Veeam, Backblaze and Arq.

This template runs one service, **duplicati**: the upstream Duplicati 2.4.1.0 image, pinned by digest, through a thin wrapper, with a volume at `/data` that holds the settings database, the local backup folder `/data/backups` and the local source folder `/data/source`. One public domain serves the web UI and the REST API at `/api/v1`. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /health`.

**What the wrapper fixes.** Upstream Duplicati starts with no password when none is set (it prints a one-time sign-in link in the log instead) and keeps its settings database, which holds every backup passphrase and destination credential, unencrypted when `SETTINGS_ENCRYPTION_KEY` is missing. It also answers sign-in with 403 from any Host header outside its allowlist, so on a Railway domain the login page loads and every sign-in is refused until you work out `DUPLICATI__WEBSERVICE_ALLOWED_HOSTNAMES`, and it listens on the 8200 baked into the image, ignoring Railway's `PORT`. The wrapper refuses to start without `DUPLICATI__WEBSERVICE_PASSWORD` (at least 8 characters) and `SETTINGS_ENCRYPTION_KEY`, listens on `PORT`, and allows any Host header. Measured on an unmodified `duplicati/duplicati:2.4.1.0` run locally: with no variables it started with the message `No database encryption key was found. The database will be stored unencrypted`, and a sign-in with the correct password sent with the Host `x.up.railway.app` answered 403 while the same sign-in sent with the Host `localhost` answered 200. On the wrapper the same sign-in with the right password answers 200 with an access token, and a start without the secrets exits with a message. Not reproduced on a Railway control of the incumbent listing.

**Using it.** Open the domain and sign in with `DUPLICATI__WEBSERVICE_PASSWORD`. Add a backup, pick a destination (S3, B2, SFTP, WebDAV, a cloud drive, or the local folder `/data/backups`), choose the source folders, and set a schedule. Every setting is also reachable through the REST API, so an agent can create, run and restore backups without the web UI. Keep `SETTINGS_ENCRYPTION_KEY` and write it down: it protects the stored settings, and changing it later locks you out of the existing settings database. Redeploys keep the same login and the same backup jobs.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `duplicati` service)
- Private URL: `http://duplicati.railway.internal:8080`
- Credentials: the variable `DUPLICATI__WEBSERVICE_PASSWORD` on the `duplicati` service is the web login; `SETTINGS_ENCRYPTION_KEY` encrypts the stored settings and is not sent by any client
- Auth: `POST /api/v1/auth/login` with a JSON body `{"Password":"...","RememberMe":false}` returns `AccessToken`; send it as the header `Authorization` with the value `Bearer` plus a space plus the token on every `/api/v1` call. Without the token a write answers 401. There is no account registration.
- Health: `GET /health` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| duplicati | `ghcr.io/bon5co/duplicati-railway:2.4.1.0@sha256:de48ebdf44339efd2725bf7a8df4dd7c806a0bd35a6763c2193ac912c73b4c7e` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DUPLICATI__WEBSERVICE_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/duplicati-or-just-updated-self-hosted-en)
