# Deploy HarnessRouter on Railway

Run Claude Code, Codex and more agents behind one API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-harnessrouter)

## About

HarnessRouter Community Edition 0.37.13 runs as one container on Railway, with a Console, Gateway and Runner sharing a /data volume.

This template runs HarnessRouter Community Edition 0.37.13 as a single container, with the Console, Gateway and Runner all inside one service and state kept on a /data volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| HarnessRouter | `ghcr.io/onepush-dev/harnessrouter:0.37.13` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HR_SECRET_KEY` | (secret) | Secret key that signs session cookies and encrypts stored provider credentials. Generated at deploy; keep it stable or existing sessions and saved keys stop working. |
| `HR_AUTH_PASSWORD` | (secret) | Password for the console's single operator account (username: harnessrouter). Generated at deploy; change it later from the Profile page. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-harnessrouter)
