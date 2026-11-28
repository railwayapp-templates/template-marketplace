# Deploy railway-template-builder on Railway

Describe a template idea — the agent builds, deploys and publishes it.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/template-builder)

## About

Hosting Template Builder is one Railway service: a Node 22 container (non-root, git + curl + the pinned Railway CLI bundled) with a `/data` volume holding the SQLite database (WAL), the AES key file, and every build workspace. Deploys are healthcheck-gated on a relative dotless `api/health` route that performs zero upstream calls, so the service boots healthy before any token exists: every build op stays paused in guided states naming the exact missing piece and its deep link, and completing the wizard unpauses everything without a redeploy. The build loop runs in the same service - shells execute with an allowlisted env in the build's sandbox, and every build keeps its workspace for resume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| railway-template-builder | [lNamelessl/template-builder](https://github.com/lNamelessl/template-builder) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `APP_ACCESS_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** JavaScript, CSS, HTML, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/template-builder)
