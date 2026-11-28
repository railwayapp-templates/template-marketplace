# Deploy VersityGW | (Just Updated) S3 Gateway, S3-Compatible Object Storage on a Volume, Keys Generated on Railway

VersityGW S3 gateway: S3-compatible object storage on a volume, keys on

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/versitygw-or-just-updated-s3-gateway-s3-)

## About

**Built for an LLM agent to deploy and use.** There is no console to open and nothing to fill in: the S3 access key and secret are generated at deploy time and valid from the first boot. The contract below lists every URL, variable name and the one script that proves it works.

VersityGW is an open-source (Apache 2.0) S3 gateway. It speaks the S3 API to any client or SDK (aws-cli, boto3, rclone, MinIO client, the JavaScript and Go SDKs) and stores the objects as ordinary files on a filesystem: each bucket is a directory and each object is a file, so what the gateway wrote is readable without it. It is a single Go binary with no database.

This template runs one service, the official **VersityGW v1.10.0** image (`ghcr.io/versity/versitygw`, pinned by digest), with a volume at `/var/lib/versitygw`. The POSIX backend keeps buckets and objects under `/var/lib/versitygw/data` and the gateway's own user store under `/var/lib/versitygw/iam`, so objects, object metadata and extra users all survive a redeploy. The gateway listens on the port Railway injects, with path-style addressing and the region `us-east-1`. A built-in web console is served on the same port under `/ui` and is also the health endpoint. Allow about a minute for the first deploy to turn healthy.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` of the `versitygw` service, used below as `S3_URL`. It serves the S3 API at `/` (path-style, region `us-east-1`) and the web console at `/ui`.
- Private URL: `http://versitygw.railway.internal:8080` (the same S3 API for other services in the project)
- Credentials: `ROOT_ACCESS_KEY_ID` (the S3 access key) and `ROOT_SECRET_ACCESS_KEY` (the S3 secret key). Both stay the same across redeploys.
- Auth: AWS Signature Version 4 on every S3 request, service `s3`, region `us-east-1`; any S3 SDK does this from the two variables. Requests without a signature return 403. The web console signs in with the same two values.
- Health: `GET /ui` returns 200 with no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| versitygw | `ghcr.io/versity/versitygw:v1.10.0@sha256:89cad13cc981986ee284cbafea4613f9533ce6fd5f37a2c96c4c4fb8adb3a316` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ROOT_SECRET_ACCESS_KEY` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'mkdir -p /var/lib/versitygw/data /var/lib/versitygw/iam; exec /usr/local/bin/versitygw --port ":${PORT:-8080}" --webui-s3-prefix /ui --iam-dir /var/lib/versitygw/iam posix /var/lib/versitygw/data'`
- **Healthcheck:** `/ui`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/versitygw`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/versitygw-or-just-updated-s3-gateway-s3-)
