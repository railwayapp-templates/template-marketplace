# Deploy Alarik | (Just Updated) MinIO Alternative, S3-Compatible Object Storage, Keys Generated on Railway

Alarik S3-compatible object storage, MinIO alternative, keys generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/alarik-or-just-updated-minio-alternative)

## About

**Built for an LLM agent to deploy and use.** There is no wizard and no form to fill in: the S3 access key, the S3 secret key and the console admin password are generated at deploy time, and the contract below lists every URL, variable name and the one script that proves the store works. Create a bucket, put an object, read it back, with nothing but `curl`.

Alarik is an open-source (Apache-2.0) S3-compatible object storage server written in Swift, with a web console for buckets, objects, users and access keys. It works with the AWS CLI, `rclone` and any S3 SDK. This template runs the official **Alarik 1.0.0-beta-16** server and console images, both pinned by digest, as two services with the server data on a Railway volume.

This template runs two services. `alarik` is the S3 API and admin API, with a volume at `/app/Storage` that holds the bucket data and Alarik's own metadata store, so there is no database to run beside it. `console` is the web UI and has no state. Three things are handled for Railway:

- **Writable volume.** Railway mounts volumes root-owned while the image runs as an unprivileged user, so the volume would be read-only. The service runs as root and logs the owner and writability of `/app/Storage` at boot.
- **Dual-stack bind.** The server listens on `::` and port 8080, so the public domain, the healthcheck and the private network all reach it.
- **Generated credentials.** `DEFAULT_ACCESS_KEY`, `DEFAULT_SECRET_KEY`, `ADMIN_PASSWORD` and the token signing key `JWT` are random per deploy, so there is never a well-known credential live on a public URL.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` of the `alarik` service, also published as the variable `API_BASE_URL` (already including `https://`). The web console is the public domain of the `console` service, published as `CONSOLE_BASE_URL`.
- Private URL: `http://alarik.railway.internal:8080`, for services in the same project
- Credentials: the variables `DEFAULT_ACCESS_KEY` and `DEFAULT_SECRET_KEY` on the `alarik` service for S3, and `ADMIN_USERNAME` with `ADMIN_PASSWORD` for the console. They stay the same across redeploys.
- Auth: AWS Signature V4, service `s3`, region `us-east-1`, path-style addressing (`$API_BASE_URL/BUCKET/KEY`). A request with a wrong key returns 403.
- Health: `GET /livez` returns 200, no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| console | `ghcr.io/achtungsoftware/alarik-console:1.0.0-beta-16@sha256:8e2e7b593d71632533e7f32c2eefba7e4695f4c65a76d12319bb486fb3d2755f` | Web service |
| alarik | `ghcr.io/achtungsoftware/alarik:1.0.0-beta-16@sha256:e658728db18b26921065d60a289551db7e15743dead1312ca8e654b3e9ea8d12` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |
| `ADMIN_USERNAME` | (secret) |
| `DEFAULT_SECRET_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'echo "[railway] alarik uid=$(id -u) owner=$(stat -c %u:%g /app/Storage) writable=$(test -w /app/Storage && echo yes || echo no)"; cd /app && exec ./Alarik serve --env production --hostname :: --port 8080'`
- **Healthcheck:** `/livez`
- **Volume:** `/app/Storage`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/alarik-or-just-updated-minio-alternative)
