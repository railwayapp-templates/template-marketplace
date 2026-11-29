# Deploy Dufs on Railway

Share files from one volume: web UI, uploads, WebDAV, search.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dufs-on-railway)

## About

Dufs is a tiny, fast file server: a web UI for browsing, uploading, searching, and editing files, plus WebDAV and a REST-style API — all in one Rust binary. The whole server is 2 MB, it needs no database, and everything it serves lives on a single volume.

Hosting Dufs takes one service and one volume. The official image is `FROM scratch` with no shell, so this template wraps the pinned binary in a 3-line Alpine layer — that lets the start command read the admin credentials and the injected `PORT` from variables instead of baking them in. Anonymous requests are refused; the admin signs in with basic auth and gets full read-write over `/data`, including WebDAV mounts from desktop clients. There is deliberately no health-check path: the UI is auth-gated, so Railway finishes the deploy as soon as the server starts, which a 2 MB binary does in well under a second.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dufs | [codestorm-official/dufs](https://github.com/codestorm-official/dufs) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port |
| `DUFS_PASSWORD` | (secret) | Auto-generated at deploy. Admin password - copy it from the Variables tab to sign in. Dufs has no complexity policy; the value works as generated. |
| `DUFS_USERNAME` | (secret) | FILL IN optional: the admin sign-in username; keep admin or change it. |

## Configuration

- **Start command:** `/bin/sh -c 'exec dufs /data -p "${PORT:-3000}" -a "${DUFS_USERNAME}:${DUFS_PASSWORD}@/:rw" --allow-all'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/dufs-on-railway)
