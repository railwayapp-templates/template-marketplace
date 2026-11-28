# Deploy CyberChef | (Just Updated) Data Decoder, Encoder and Analyser, Gzip-Served for a 3.9 MB Load on Railway

CyberChef self-hosted data decoder, encoder and cipher toolkit web app

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cyberchef-or-just-updated-data-decoder-e)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill, there is nothing to log in to, and the app is served compressed so the first load is about 3.9 MB instead of 13.6 MB. CyberChef is the "Cyber Swiss Army Knife" from GCHQ: a browser app with 400+ operations to decode, encode, hash, encrypt, decompress and parse data, from Base64 and hex to AES, JWT and file carving.

This template runs one service, **cyberchef**: the upstream CyberChef v11.5.0 nginx image, pinned by digest, through a thin wrapper. One public domain serves the app, and the listener is on Railway's injected `PORT`. The healthcheck is `GET /healthz`. There is no volume and no variable: CyberChef runs entirely in the visitor's browser, so the server only hands out static files and stores nothing.

**What the wrapper fixes.** Upstream's nginx sends the 13.6 MB `main.js` uncompressed even though the build ships `main.js.gz` beside it. The wrapper enables `gzip_static`, so a client that accepts gzip downloads 3.97 MB instead (measured: 13,616,390 bytes against 3,973,592). It also sizes nginx workers from the container's cgroup rather than the host's cores, revalidates the unhashed bundles on every load so an upgrade is never served stale, caches the content-hashed fonts and images for a year, and adds `nosniff` and `no-referrer` headers.

**Using it.** Open the domain. To hand someone a ready operation, put the recipe in the URL fragment, for example `https://DOMAIN/#recipe=To_Hex('Space',0)`. The fragment never reaches the server. The offline build is served too, at `/CyberChef_v11.5.0.zip`. Because the app has no server API, an agent that wants to run operations in code uses the `cyberchef` npm package (the Node API) and uses this deployment as the browser front end for people.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `cyberchef` service)
- Private URL: `http://cyberchef.railway.internal:8080`
- Credentials: none; the deploy has no variables and the app has no login
- Auth: none. CyberChef is a static site, so every GET is public and there is no write endpoint; a POST is refused with 405
- Health: `GET /healthz` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cyberchef | `ghcr.io/bon5co/cyberchef-railway:11.5.0@sha256:e7d86ea067ff7ece518962b438ece3d08c4968a3d8497211dfb7d8fa307193fe` | Web service |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/cyberchef-or-just-updated-data-decoder-e)
