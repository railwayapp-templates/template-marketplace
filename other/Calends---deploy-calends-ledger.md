# Deploy Calends on Railway

Self-hosted subscription ledger with renewal reminders and reports

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-calends-ledger)

## About

Calends is a private, single-owner ledger for subscriptions, shared plans and prepaid balances, and this Railway template runs the unmodified upstream image as one container with a SQLite volume.

This Railway template is independent community packaging of the unmodified Calends 1.35.0 image from imetn/calends, which is MIT licensed. It is not affiliated with or endorsed by the upstream authors. It runs as one container with a single SQLite ledger on a persistent volume at /data.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| calends | `ghcr.io/onepush-dev/calends:1.35.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `SITE_URL` | - | Public HTTPS address of the app (your Railway domain), used in reminder and calendar-feed links. |
| `SETUP_TOKEN` | (secret) | Generated setup token (32 chars). Only asked for if no password exists, so nobody can claim the ledger. |
| `OWNER_PASSCODE` | - | Generated first owner password (24 chars). Sign in with it; Calends then stores it as a salted hash and you can change it in Settings. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-calends-ledger)
