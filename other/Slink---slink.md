# Deploy Slink on Railway

Self-hosted image sharing service.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/slink)

## About

Self-hosted image sharing with a small Railway volume-initialization adapter, pinned to Slink v1.14.7. The image and adapter source are pinned; the existing single-service topology and persistent data paths are retained.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Slink | [monotykamary/railway-template-slink](https://github.com/monotykamary/railway-template-slink) (branch: chore/railway-20261212-slink) | Web service |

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
| `STORAGE_PROVIDER` | local | Storage provider to point to local volume. |
| `USER_APPROVAL_REQUIRED` | false | Require approving user emails to activate to upload. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app`

**Category:** Other · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/slink)
