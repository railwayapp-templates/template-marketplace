# Deploy Bun on Railway

A minimal Bun web server with no dependencies.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/PnQkK-)

## About

[Bun](https://bun.sh) is an all-in-one JavaScript runtime and toolkit built for speed. It ships with a bundler, a test runner and a Node.js-compatible package manager, and runs TypeScript directly without a build step.

This template deploys a minimal Bun web server from the [alphasecio/bun](https://github.com/alphasecio/bun) repository. Railway builds it from the repo's Dockerfile on Bun 1.4.5, serves it on a public HTTPS domain, and checks `/healthz` before sending traffic to a new deploy. The server returns a home page, a 404 page and static files from `public/` with security headers, and listens on the port in the `PORT` variable. Fork the repository, change `index.ts`, and push to deploy your own app.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| bun | [alphasecio/bun](https://github.com/alphasecio/bun) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the app listens on; Railway routes public traffic to it. |

## Configuration

- **Start command:** `bun run index.ts`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, HTML, CSS, Dockerfile

[View on Railway →](https://railway.com/deploy/PnQkK-)
