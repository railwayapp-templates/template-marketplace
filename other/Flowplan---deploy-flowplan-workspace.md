# Deploy Flowplan on Railway

Self-hosted team wiki with docs, databases, whiteboards and journal

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-flowplan-workspace)

## About

Flowplan is an open-source, self-hosted team workspace for documents, databases, whiteboards and a daily journal.

Flowplan is free software under the AGPL-3.0, and this template runs the unmodified upstream image ghcr.io/yannicschuller/flowplan:0.9.4 as one service on Railway.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| flowplan | `ghcr.io/yannicschuller/flowplan:0.9.4` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `APP_URL` | - | Public HTTPS address of this instance (the Railway domain), used for sign-in redirects, cookies, passkeys and links. Change it to your custom domain before creating the first account. |
| `FLOWPLAN_SETUP_TOKEN` | (secret) | Generated setup token. Create the first administrator account at your public APP_URL path /register with the query parameter setup set to this token. Without it nobody can claim the instance. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-flowplan-workspace)
