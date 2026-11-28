# Deploy OpenSEO (Self-Hosted) on Railway

Self-host OpenSEO with accounts, a prebuilt image, and bucket storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openseo-self-hosted)

## About

OpenSEO is an open-source SEO platform for keyword research, rank tracking, backlink and competitor analysis, site audits, and AI visibility. It includes an MCP server so AI agents can work with your SEO data. This template runs an OpenSEO workspace on Railway with email and password accounts, a Railway Bucket for its data, and a public HTTPS domain.

Hosting OpenSEO (Self-Hosted) on Railway gives you a straightforward way to run your own SEO workspace without building the deployment from scratch. This template runs OpenSEO's Docker edition in one service: its runtime keeps the database and files in a Railway Bucket, a volume at `/data` holds the secrets generated on the first start, and Railway configures the public domain and healthcheck. The image is prebuilt, so Railway starts it without a build. It is a practical starting point for people who want to keep projects, keyword lists, audits, and rank history on their own infrastructure.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenSEO | `ghcr.io/hosmelq/railway-openseo-template:standalone` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Public port. Ports 8080, 8081 and 8090 are internal. |
| `AWS_REGION` | auto | S3 region of the bucket. |
| `ADMIN_EMAIL` | - | Email of the OpenSEO administrator account, created on the first start. Invite teammates later from Team settings. |
| `S3_ENDPOINT` | - | S3 endpoint of the bucket. |
| `CELLD_BUCKET` | - | Bucket that holds OpenSEO's database and files. |
| `ADMIN_PASSWORD` | (secret) | Generated password of the administrator account, used on the first start only. Change it from OpenSEO afterwards; later edits here have no effect. |
| `AWS_ACCESS_KEY_ID` | - | Bucket access key. |
| `DATAFORSEO_API_KEY` | (secret) | Base64 of your DataForSEO API login and API password in login:password format. Optional to deploy; required for live SEO data. Obtain the credentials at https://app.dataforseo.com/api-access. |
| `AWS_SECRET_ACCESS_KEY` | (secret) | Bucket secret key. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/openseo-self-hosted)
