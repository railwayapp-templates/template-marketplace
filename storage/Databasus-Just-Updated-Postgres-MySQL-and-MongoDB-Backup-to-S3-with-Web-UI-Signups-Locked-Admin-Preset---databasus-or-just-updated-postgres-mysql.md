# Deploy Databasus | (Just Updated) Postgres, MySQL and MongoDB Backup to S3 with Web UI, Signups Locked, Admin Preset on Railway

Databasus database backup: Postgres, MySQL, MongoDB to S3, signups locked

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/databasus-or-just-updated-postgres-mysql)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator account is created at first boot from a generated password, and registration is closed before the service is reachable. Databasus is an open-source, self-hosted database backup tool: schedule backups of PostgreSQL, MySQL, MariaDB and MongoDB to S3, Google Drive, SFTP, Cloudflare R2 and other storages from one web UI, with retention, notifications and one-click restore.

This template runs one service, **databasus** (the web UI, the API and an embedded PostgreSQL that holds Databasus's own settings, on one public domain), with a volume at `/databasus-data` holding that metadata, the encryption secret key and any local backups, so your schedules, storages and backup history survive redeploys.

**Locked down from boot.** Upstream leaves registration open and the first account to register becomes the instance administrator, so on a public domain whoever finds it first owns your backups. The wrapper registers the administrator `ADMIN_EMAIL` with the generated `ADMIN_PASSWORD` the moment the app answers, then turns external registration off, and only then opens the public port; nothing public reaches a half-set-up instance. A redeploy finds the administrator again and logs `already exists`. Databasus listens on a fixed port 4005 and ignores Railway's injected `PORT`, so the wrapper relays `PORT` to it and the healthcheck reaches the app. Upstream is Databasus v3.70.0, pinned by digest.

**Using it.** Open `https://YOUR_DOMAIN`, sign in as `ADMIN_EMAIL` with `ADMIN_PASSWORD`, add a database (any host Databasus can reach, including your other Railway databases over the private network), add a storage, and set a schedule. Keep the volume's `secret.key`: it encrypts the stored database and storage credentials.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `databasus` service); API base `/api/v1`
- Private URL: `http://databasus.railway.internal:4005` (the app's own port; the public port 8080 is a relay to it)
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `databasus` service
- Auth: `POST /api/v1/sessions` with `{"email":"$ADMIN_EMAIL","password":"$ADMIN_PASSWORD"}` returns `{"token"}`; send it as `Authorization: Bearer $TOKEN`. A write without a token answers `401` and with a wrong token `401`. A signup by anyone else answers `403 registration_closed`.
- Health: `GET /api/v1/system/health` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| databasus | `ghcr.io/bon5co/databasus-railway:3.70.0@sha256:75b31f2626404b8c47a0bd620f20ba16dbeecb48d56323f2147195c554ed1436` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/databasus-data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/databasus-or-just-updated-postgres-mysql)
