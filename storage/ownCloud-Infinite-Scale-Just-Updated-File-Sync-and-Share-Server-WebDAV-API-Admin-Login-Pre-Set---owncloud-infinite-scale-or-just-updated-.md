# Deploy ownCloud Infinite Scale | (Just Updated) File Sync and Share Server, WebDAV API, Admin Login Pre-Set on Railway

ownCloud Infinite Scale file sync server, WebDAV and Graph API, login set

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/owncloud-infinite-scale-or-just-updated-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields. ownCloud Infinite Scale (oCIS), the Go rewrite of ownCloud that serves file sync, sharing, WebDAV and a Graph API from one binary, comes up with its admin login already created from a generated password, a volume that keeps configuration, users and files across redeploys, and a public HTTPS address. The contract below lists every address, variable name and one script that writes a file over WebDAV and reads it back.

oCIS here is the official `owncloud/ocis` image, version 8.2.3, with its built-in identity provider, user directory, search, thumbnails and spaces. Desktop, iOS and Android ownCloud clients, the ownCloud Web UI and any WebDAV client connect to it.

This template runs one service from a wrapper image pinned by digest. On first boot the wrapper runs `ocis init` with the admin password from `OCIS_ADMIN_PASSWORD`; the generated configuration and every internal secret are kept on the single volume mounted at `/var/lib/ocis`, together with all user data, so redeploys keep the same login, users and files. The wrapper also hands the Railway volume (mounted root-owned) to the server's user, write-tests it at every boot, listens on Railway's port, and turns on HTTP basic auth at the proxy so scripts and agents can call WebDAV and the Graph API with `admin:password` instead of running an OpenID Connect flow. Browsers and ownCloud apps keep using the normal OpenID Connect sign-in.

The admin password is set once, on first boot. Changing `OCIS_ADMIN_PASSWORD` afterwards does not change the stored password; change it in the Web UI or through the Graph API. The public address `OCIS_URL` must match the domain users open (the identity provider validates it), so if you add a custom domain, change `OCIS_URL` to `https://your.domain` and redeploy. oCIS idles near 250 MB of memory and grows with users and indexed files.

### Agent contract

- Public URL: `OCIS_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`)
- Private URL: `http://ocis.railway.internal:8080`
- Credentials: `OCIS_ADMIN_PASSWORD` (generated, 32 characters); the user name is `admin`
- Auth: HTTP basic auth with user `admin` and password `$OCIS_ADMIN_PASSWORD` on WebDAV (`/remote.php/dav/files/admin/`) and the Graph API (`/graph/v1.0/`); the browser UI and apps use OpenID Connect at `/.well-known/openid-configuration`
- Health: `GET /healthz` returns 200 without authentication; WebDAV and Graph calls without credentials return 401

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ocis | `ghcr.io/bon5co/ocis-railway:latest@sha256:dd72e4207e7cf0da71bbfc8fa3d3ad7a7ff1f3c1f36afdc08d6adabc9b805624` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `OCIS_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/ocis`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/owncloud-infinite-scale-or-just-updated-)
