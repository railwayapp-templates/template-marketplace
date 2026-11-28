# Deploy CodeOtter on Railway

Self-hosted AI code review: PR scores, merge gates, local or BYOK models

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/codeotter)

## About

CodeOtter is a self-hosted AI pull request reviewer. Every PR gets six calibrated 0–100 scores, nine yes/no merge gates, a written review with severity-ranked findings and committable inline fixes. It works with GitHub, Bitbucket, Azure DevOps, Forgejo and Gitea, using your own model keys or local open-weight models.

This template runs the official `ghcr.io/dharmeshgurnani/codeotter` image: the Node server and its bundled PocketBase database in one service. A volume on `/app/pb_data` keeps reviews, accounts and settings across redeploys, and the database admin password is generated for you. After deploy, open the public URL and sign in: the first account becomes the owner. Onboarding then connects your git provider (it can create a GitHub App for you), picks the review model and onboards repositories. No variables need to be filled in before deploying.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| codeotter | `ghcr.io/dharmeshgurnani/codeotter:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 4747 | Web Dashboard |
| `PB_ADMIN_PASSWORD` | (secret) | Default Database Cred |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/pb_data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/codeotter)
