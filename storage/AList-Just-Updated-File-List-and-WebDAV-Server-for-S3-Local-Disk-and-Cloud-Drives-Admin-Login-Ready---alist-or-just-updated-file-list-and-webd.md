# Deploy AList | (Just Updated) File List and WebDAV Server for S3, Local Disk and Cloud Drives, Admin Login Ready on Railway

AList file list and WebDAV server: S3, local, cloud drives, admin API ready

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/alist-or-just-updated-file-list-and-webd)

## About

**Built for an LLM agent to deploy and use.** The deploy form has one field and it is already filled: `ALIST_ADMIN_PASSWORD` is generated for you. AList, the open-source file list and WebDAV server, comes up with an `admin` account that already exists, a volume that keeps its database and files across redeploys, and a public HTTPS address. The contract below lists every address, variable name and one script that signs in, mounts a storage and writes a file over WebDAV.

AList here is the official `xhofe/alist` image, version 3.66.0, pinned by digest. It puts many storages behind one web UI and one API: local disk, S3-compatible buckets, WebDAV, FTP/SFTP and dozens of cloud drives. Every storage is also served as a WebDAV share, so any WebDAV client, rclone or an agent's HTTP tool reads and writes through the same login.

This template runs one service from the upstream image, with a start command that does the three things the image's defaults get wrong on Railway: it makes AList listen on Railway's injected `PORT` (the healthcheck dials that port, not the domain's target port), it binds the dual-stack wildcard so other services reach it over the private network as well as the public edge, and it creates `/opt/alist/data/files` on the volume so a Local storage has a root folder from the first minute.

The admin account is created on the first boot from `ALIST_ADMIN_PASSWORD` (username `admin`). The account lives in the SQLite database on the volume mounted at `/opt/alist/data`, together with the JWT secret and the storage list, so the password and every mounted storage survive redeploys. Changing the variable later does not change an existing account's password; change it in AList's admin page.

AList stores no files of its own beyond what you put in the Local storage. The Local storage at `/opt/alist/data/files` is on the volume, so files written there persist. Other storages (S3, WebDAV, cloud drives) hold their data at the provider and AList keeps only the connection settings.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the `alist` service's generated domain)
- Private URL: `http://alist.railway.internal:8080`
- Credentials: username `admin`, password in the variable `ALIST_ADMIN_PASSWORD`
- Auth: the JSON API takes the token from `POST /api/auth/login` (`{"username","password"}` returns `data.token`) in the `Authorization` header, with no `Bearer` prefix; WebDAV at `/dav/MOUNT/PATH` takes HTTP Basic with the same username and password and answers 401 without it
- Health: `GET /ping` returns 200 `pong` without authentication

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| alist | `xhofe/alist@sha256:afa909f81817770520df07515287eb3df3d4e3c6631ca28b02cbae8499149b39` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ALIST_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'mkdir -p /opt/alist/data/files; export HTTP_PORT="$PORT" ADDR=""; exec /entrypoint.sh'`
- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/alist/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/alist-or-just-updated-file-list-and-webd)
