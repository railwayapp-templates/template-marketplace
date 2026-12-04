# Deploy PrivateBin on Railway

Zero-knowledge encrypted pastebin with expiring share links

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/privatebin-2)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/privatebin-2?utm_campaign=privatebin)

![PrivateBin paste form](https://raw.githubusercontent.com/INAPP-Mobile/privatebin/main/assets/privatebin-ui.png)

PrivateBin is a minimalist, open-source online pastebin where the server has zero knowledge of pasted data — text is encrypted and decrypted in the browser using 256-bit AES, so the server never sees the plaintext. This template ships PrivateBin 2.1.1 (Zlib license) pinned by digest as a single service with pastes on a persistent volume — no database, no accounts, no setup — so the deploy form has zero fields.

One click deploys a single PrivateBin service with a persistent volume at `/srv/data`. Pastes and comments live on the volume — no separate database service to wire up. The first boot lands straight on the working paste form; there is nothing to configure. Railway's injected `PORT` is honored on every boot, the rate limiter reads the real visitor IP from `X-Forwarded-For`, and the public URL is derived from the live domain.

What gets deployed:

- **privatebin** — PrivateBin 2.1.1 (nginx + PHP-FPM 8.5) with filesystem storage, volume `/srv/data`

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| privatebin | [INAPP-Mobile/privatebin](https://github.com/INAPP-Mobile/privatebin) | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/srv/data`

**Category:** Storage · **Languages:** Dockerfile, PHP, Shell

[View on Railway →](https://railway.com/deploy/privatebin-2)
