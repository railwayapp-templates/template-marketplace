# Deploy Filestash | (Just Updated) Self-Hosted Web File Manager, Dropbox Alternative for S3, SFTP, WebDAV, FTP, Admin Login Generated on Railway

Filestash web file manager for S3, SFTP, WebDAV, FTP, SMB, Google Drive

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/filestash-or-just-updated-self-hosted-we)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password is generated, the server cannot start without it, and the configuration and database live on a volume. Filestash is a self-hosted web file manager that puts S3, SFTP, FTP, WebDAV, SMB, Google Drive, Dropbox and other storage behind one browser UI, with an admin console, sharing, and plugins for image, video and office viewers, an open-source alternative to Dropbox, Google Drive and ownCloud as a front end for storage you already own.

This template runs one service, **filestash**: the upstream Filestash image, pinned by digest, through a thin wrapper, with a volume at `/app/data` that holds the configuration and database in `state`, and the home of the local storage backend in `files`. One public domain serves the file manager at `/` and the admin console at `/admin`. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /healthz`.

**What the wrapper fixes.** Upstream Filestash starts with no admin password, so the first visitor to `/admin` chooses one and owns the instance, including every storage credential saved in its configuration. It listens on the 8334 baked into the image and ignores Railway's `PORT`, it runs as uid 1000 and cannot write a root-owned Railway volume, and it takes `ADMIN_PASSWORD` only as a bcrypt hash, so a plain password put there is stored as given and every login is refused. The wrapper refuses to start without `ADMIN_PASSWORD` (12 to 72 characters), hashes it with bcrypt at every start, listens on `PORT`, fixes the volume owner and then drops to uid 1000. Measured on an unmodified Filestash image run locally: with no variables an anonymous request read `/admin/api/config`, and with a plain `ADMIN_PASSWORD` the correct password answered `Invalid Password`. On the wrapper an anonymous read and write of the configuration answer 403, the generated password signs in and returns an admin token, and a start without the password exits with a message. Not reproduced on a Railway control of the incumbent listing.

**Using it.** Open the domain, go to `/admin`, and sign in with `ADMIN_PASSWORD`. Add storage backends (S3, SFTP, WebDAV, FTP, SMB, Google Drive and others) and enable the plugins you want, then open the domain and connect to a backend from the login page. The admin configuration is also reachable through the API at `/admin/api/config`, so an agent can read and change settings without the console. Setting `ADMIN_PASSWORD` again overrides a password changed in the console at the next restart. Redeploys keep the same login and the same configuration.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `filestash` service)
- Private URL: `http://filestash.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `filestash` service is the admin login, given as plain text
- Auth: `POST /admin/api/session` with a JSON body `{"password":"..."}`, an `Origin` header equal to the public URL and the header `Accept: application/json` returns `access_token`; send it as the header `Authorization` with the value `Bearer` plus a space plus the token on every `/admin/api` call. Without the token a read or write of `/admin/api/config` answers 403. There is no account registration.
- Health: `GET /healthz` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| filestash | `ghcr.io/bon5co/filestash-railway:20261118@sha256:e23348068a7258404b05856b8080ad8e6df7fb54afa070f4368ce4ae8105c24d` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/filestash-or-just-updated-self-hosted-we)
