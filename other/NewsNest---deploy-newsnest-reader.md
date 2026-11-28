# Deploy NewsNest on Railway

Self-hosted news reader with optional AI ranking

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-newsnest-reader)

## About

This template runs NewsNest, a self-hosted news reader that gathers your RSS and Atom feeds into one front page and can optionally rank stories against your interests with an AI key you add later.

NewsNest is an MIT-licensed, self-hosted news reader that gathers your RSS and Atom feeds, GitHub release feeds and OPML imports into one front page. This is independent community packaging of Lucifix/newsnest and is not affiliated with or endorsed by the upstream author.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| newsnest | `ghcr.io/onepush-dev/newsnest:0.7.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `NEWSNEST_PASSWORD` | (secret) | Shared login password for the web UI, generated per deploy |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/newsnest`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-newsnest-reader)
