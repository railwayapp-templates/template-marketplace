# Deploy atproto-qr.app on Railway

A QR code generator app that stores your QR codes in your Bsky profile.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/atproto-qrapp)

## About

atproto-qr.app is a QR code studio where saved codes live as atproto records in your own PDS, not on someone else's server. Design styled codes, then sign in with a Bluesky or any atproto handle to keep them editable, restyle them, and rename them without breaking printed copies.

Live demo: https://atproto-qr.app

Hosting is a static build. Railpack runs the Vite build and Caddy serves `dist/` with an SPA fallback and a `/health` endpoint, so there is no database, no worker, and no server-side state. The one value you must set is `VITE_DOMAIN`, the exact origin visitors will use, because the OAuth client metadata and the origin baked into every QR code are generated at build time. Add `VITE_OWNER_HANDLE` to run as a personal instance on a short domain like `qr.yourname.dev`, then redeploy after changing either value. Leave it unset and you get the multi-user app with per-handle URLs instead.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| atproto-qr.app | [metruzanca/atproto-qr.app](https://github.com/metruzanca/atproto-qr.app) | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `VITE_DOMAIN` | Your domain or your handle. A strong recommendation is to use qr.<yourhandle>. |
| `VITE_OWNER_HANDLE` | (optional) if set will reject anyone else from using the app and codes no longer include handle in the url for shorter/smaller qr codes |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** TypeScript, CSS, HTML

[View on Railway →](https://railway.com/deploy/atproto-qrapp)
