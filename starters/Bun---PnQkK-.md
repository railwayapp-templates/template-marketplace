# Deploy Bun on Railway

A minimal Bun web application.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/PnQkK-)

## About

[Bun](https://bun.sh) is an all-in-one JavaScript runtime and toolkit built for speed. It ships with a bundler, a test runner and a Node.js-compatible package manager, and runs TypeScript directly without a build step.

This template deploys a minimal Bun web server from the [alphasecio/bun](https://github.com/alphasecio/bun) repository. Railway builds the app from the repo, starts it with `bun run index.ts`, and serves it on a public HTTPS domain. The server listens on the port in the `PORT` variable. Fork the repository, change `index.ts`, and push to deploy your own app.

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
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, HTML, CSS, Dockerfile

[View on Railway →](https://railway.com/deploy/PnQkK-)
