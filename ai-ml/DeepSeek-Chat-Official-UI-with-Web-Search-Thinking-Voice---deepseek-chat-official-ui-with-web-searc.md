# Deploy DeepSeek Chat — Official UI with Web Search, Thinking & Voice on Railway

Official DeepSeek chat client: web search, deep thinking, files, voice

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deepseek-chat-official-ui-with-web-searc)

## About

This template provisions exactly one service: a digest-pinned `caddy:2-alpine` container serving the official client's fully static build. The Dockerfile clones [deepseek-ai/chat-demo](https://github.com/deepseek-ai/chat-demo) at the pinned commit SHA, builds it with pnpm 12.6.0 and rspack on `node:22-alpine`, and copies the resulting `dist/` into a pure Caddy runtime — there is no Node process, no database, and no volume. Caddy serves the SPA with a fallback to `index.html`, zstd/gzip encoding, and security headers; the healthcheck probes the real `/health` route (200, unauthenticated, dotless). Deployments restart on failure up to 10 times. Since there is no server-side state, redeploys and restarts are free of migration or seeding concerns — all user state is in the visitor's browser (localStorage for the key and settings, IndexedDB for history and attachments).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| deepseek-chat | [lNamelessl/deepseek-chat](https://github.com/lNamelessl/deepseek-chat) | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/deepseek-chat-official-ui-with-web-searc)
