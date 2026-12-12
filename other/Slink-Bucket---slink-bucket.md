# Deploy Slink + Bucket on Railway

Self-hosted image sharing service with a bucket!

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/slink-bucket)

## About

This template deploys **Slink 1.14.7**, a self-hosted image-sharing application, using the official image pinned by digest. It includes one Slink service, one persistent application volume, and one Railway bucket for image objects. No separate PostgreSQL or MySQL service is deployed.

Set `ADMIN_EMAIL` before deployment. Railway generates `ADMIN_PASSWORD`; use it with your configured email for the first login, then change it through Slink. Keep the generated bucket references intact.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| slink | `anirdev/slink:v1.14.7@sha256:b76220fd4ec8b9cd8d739c3271fb29da0d7c8d51b171f22bfa9394ac843b9144` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | App timezone. |
| `PORT` | 3000 | Server port. |
| `ORIGIN` | - | Host public URL origin. |
| `ADMIN_EMAIL` | - | Administrator email to use to login. |
| `ADMIN_PASSWORD` | (secret) | Administrator email to use to login. |
| `ADMIN_USERNAME` | (secret) | Administrator username to login. |
| `IMAGE_MAX_SIZE` | 15M | Maximum image size per upload. |
| `AMAZON_S3_BUCKET` | - | S3 bucket name. |
| `AMAZON_S3_REGION` | - | S3 bucket region. |
| `STORAGE_PROVIDER` | s3 | Storage provider to point to S3 bucket. |
| `AMAZON_S3_ENDPOINT` | - | Custom S3 endpoint. |
| `USER_APPROVAL_REQUIRED` | false | Require approving user emails to activate to upload. |
| `AMAZON_S3_ACCESS_KEY_ID` | - | S3 access key ID. |
| `AMAZON_S3_SECRET_ACCESS_KEY` | (secret) | S3 secret access key. |
| `AMAZON_S3_USE_CUSTOM_PROVIDER` | true | Enable for Minio or other S3-compatible services. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app`

**Category:** Other

[View on Railway →](https://railway.com/deploy/slink-bucket)
