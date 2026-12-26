# Deploy yily on Railway

Lightweight self-hosted secret manager for API keys and tokens

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/yily)

## About

Yily is a lightweight, self-hosted secret manager. It stores and manages API keys, passwords, tokens and other sensitive values in one place, encrypted with AES-256-GCM at rest. A fast, simple alternative to HashiCorp Vault or Infisical, it ships as a single Go binary with one SQLite file — easy to deploy, back up and run anywhere.

Hosting Yily is minimal. It runs as one static Go binary that serves its own web UI on port 52015, with every secret stored in a single SQLite database encrypted by your master key. This template deploys the prebuilt image and mounts a persistent volume at `/data` so your secrets survive restarts and redeploys. Two variables are generated automatically on deploy: `YILY_MASTER_KEY` — the encryption key (back it up: losing it makes every secret unrecoverable) — and `YILY_SETUP_TOKEN`, used once to create the initial super admin. Open the deployed app, complete first-run setup with the token, and start storing secrets.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| yily | `ghcr.io/yannick2009/yily:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `YILY_MASTER_KEY` | - | AES-256 master key (32-byte base64) that encrypts all secrets at rest. Back it up — losing it makes stored secrets unrecoverable. |
| `YILY_SETUP_TOKEN` | (secret) | First-run setup token required to create the initial Super Admin. Only needed once. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/yily)
