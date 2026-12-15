# Deploy marimo on Railway

Reactive Python notebooks with SQL, pandas and token auth

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/marimo-1)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/marimo-1?utm_campaign=marimo)

![marimo notebook UI](https://raw.githubusercontent.com/INAPP-Mobile/marimo/main/assets/marimo-screenshot.png)

marimo is a reactive Python notebook (24k+ GitHub stars, Apache-2.0): run a cell or move a slider and every dependent cell re-runs automatically, with no hidden state. Notebooks are pure Python files you can version with git, run as scripts, or deploy as apps — with built-in SQL, pandas, numpy, and altair included. One click deploys it as a single service with a generated token password and your notebooks on a persistent volume.

This template wraps the official upstream image (`ghcr.io/marimo-team/marimo` v0.26.1-sql), pinned by digest. The stock image starts with `--no-token` — unauthenticated Python execution for anyone who finds the URL — so this wrapper always sets a token password instead, runs as root so it can write Railway's root-owned volume, and honors Railway's injected `$PORT` on every boot.

What gets deployed:

- **marimo** — single Python service, image pinned by digest, volume at `/data` (your notebook workspace)
- **One generated form field** — the token password (`ADMIN_PASSWORD`); the login page asks for it, and there is no unauthenticated mode
- **Data stack included** — the `-sql` image variant: marimo with SQL support, pandas, numpy, altair, and the language server
- **Seeded workspace** — a welcome notebook on first boot, plus the upstream tutorials linked into the workspace

Open your Railway domain, enter the generated `ADMIN_PASSWORD`, and start editing. Notebooks you create are saved as `.py` files on the volume and survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| marimo | [INAPP-Mobile/marimo](https://github.com/INAPP-Mobile/marimo) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics · **Languages:** Dockerfile, Shell, Python

[View on Railway →](https://railway.com/deploy/marimo-1)
