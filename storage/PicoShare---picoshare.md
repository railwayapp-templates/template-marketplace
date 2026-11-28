# Deploy PicoShare on Railway

PicoShare — minimalist self-hosted file sharing with direct links

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/picoshare)

## About

PicoShare is a minimalist service for sharing images and other files: upload a file, get a direct download link, share it with anyone. Deploy it on Railway in one click — the form has a single field, a generated admin passphrase. PicoShare listens on Railway's injected `PORT` and stores everything (files included) in a SQLite database on a persistent volume at `/data`.

This template runs the pinned upstream PicoShare v1.5.4 image (`mtlynch/picoshare`, AGPL-3.0) as a single Go service. There is no companion database and no worker: the SQLite file on the `/data` volume is the whole store, and a nightly garbage collector reclaims space from deleted files. The admin logs in with the generated `PS_SHARED_SECRET` passphrase; guest links let anyone else upload without an account. `PS_BEHIND_PROXY=true` is baked in so HTTPS and client IPs behave correctly behind Railway's edge.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| picoshare | [INAPP-Mobile/picoshare](https://github.com/INAPP-Mobile/picoshare) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PS_SHARED_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/picoshare)
