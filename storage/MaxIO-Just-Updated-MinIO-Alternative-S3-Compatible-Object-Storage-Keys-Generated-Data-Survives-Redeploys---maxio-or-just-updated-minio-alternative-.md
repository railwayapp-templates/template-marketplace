# Deploy MaxIO | (Just Updated) MinIO Alternative, S3-Compatible Object Storage, Keys Generated, Data Survives Redeploys on Railway

MaxIO S3-compatible object storage, MinIO replacement, on a volume, keys on

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/maxio-or-just-updated-minio-alternative-)

## About

**Built for an LLM agent to deploy and use.** There is no wizard and no form to fill in: the access key and secret key are generated at deploy time, and the contract below lists every URL, variable name and the one script that proves the store works. Create a bucket, put an object, read it back, with nothing but `curl`.

MaxIO is an open-source (Apache-2.0) S3-compatible object storage server written in Rust, built as a single-binary replacement for MinIO. It works with the AWS CLI, `mc`, `rclone` and any S3 SDK, and ships a web console at `/ui/`. This template runs the official **MaxIO 0.4.2** image, pinned by digest, as one service with its data on a Railway volume.

This template runs one service with a volume at `/data`. Buckets are directories and objects are files under that volume, together with the SSE-S3 keyring (`/data/.maxio-keys.json`), so buckets, objects and encryption keys are all still there after a redeploy. Three things are handled for Railway:

- **Writable volume.** Railway mounts volumes root-owned while the image runs as an unprivileged user, so the volume would be read-only. The service runs as root and logs the owner and writability of `/data` at boot.
- **Port follows Railway.** The S3 API, the console and the health probe all listen on `$PORT` (8080), on both IPv4 and IPv6, so the public domain, the healthcheck and the private network reach it.
- **Generated keys.** `MAXIO_ACCESS_KEY` and `MAXIO_SECRET_KEY` are random per deploy. MaxIO refuses to start with its built-in default keys, so there is never a well-known credential live on a public URL.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` of the `maxio` service, also published as the variable `S3_ENDPOINT`
- Private URL: `http://maxio.railway.internal:8080` (also the variable `S3_PRIVATE_ENDPOINT`), for services in the same project
- Credentials: the variables `MAXIO_ACCESS_KEY` and `MAXIO_SECRET_KEY`. They stay the same across redeploys.
- Auth: AWS Signature V4, service `s3`, region `us-east-1`, path-style addressing (`$S3_ENDPOINT/BUCKET/KEY`). A request with no signature returns 403. The web console is `$S3_ENDPOINT/ui/`.
- Health: `GET /healthz` returns 200, no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| maxio | `ghcr.io/coollabsio/maxio:0.4.2@sha256:2e7fc2a32d66fb31c44ce366e8a289218d3c38fcbe25bd6fa575b4df7c0e0272` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MAXIO_SECRET_KEY` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'export MAXIO_PORT=${PORT:-8080} MAXIO_ADDRESS=:: MAXIO_DATA_DIR=/data; echo "[railway] maxio on :${MAXIO_PORT} uid=$(id -u) owner=$(stat -c %u:%g /data) writable=$(test -w /data && echo yes || echo no)"; exec maxio serve'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/maxio-or-just-updated-minio-alternative-)
