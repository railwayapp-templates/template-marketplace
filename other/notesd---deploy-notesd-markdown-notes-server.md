# Deploy notesd on Railway

Self-hosted Markdown notes with offline mobile apps and sync.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-notesd-markdown-notes-server)

## About

This template deploys notesd, a self-hosted Markdown notes server, as one Railway service with a persistent volume for your notes.

Your notes live in a single SQLite data directory on a Railway volume mounted at /data, so you decide who holds them. Independent community packaging of the unmodified upstream image, not endorsed by the notesd project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| notesd | `ghcr.io/onepush-dev/notesd:1.5.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `NOTESD_OWNER_PASSWORD` | (secret) | Password for the owner account 'admin', generated per deploy; notesd creates the owner with it on first start so sign-up is never open. |

## Configuration

- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-notesd-markdown-notes-server)
