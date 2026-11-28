# Deploy Litpage on Railway

Self-hosted Notion-style workspace: pages, databases and AI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-litpage-workspace)

## About

Litpage is an open-source workspace you run yourself, with a block editor, databases and optional AI in one Node.js process.

This template runs one service called litpage, built from ghcr.io/onepush-dev/litpage:931cd28-r2, which packages upstream commit 931cd28 without changes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| litpage | `ghcr.io/onepush-dev/litpage:931cd28-r2` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `NC_PUBLIC_URL` | - | Public HTTPS address of this Litpage instance, used for links in emails and shares. |
| `NC_BOOTSTRAP_PASSWORD` | (secret) | Generated password for the first account (admin@example.com); sign in with "Continue with a password". Kept in sync on every restart. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-litpage-workspace)
