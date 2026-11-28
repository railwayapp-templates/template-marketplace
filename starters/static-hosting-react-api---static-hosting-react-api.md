# Deploy static-hosting-react-api on Railway

Deploy and Host a React frontend and private form API with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/static-hosting-react-api)

## About

A React/Vite website served by Caddy with a separate Node.js validation API. The browser submits to the frontend's same-origin `/api/contact` path, which Caddy forwards over private networking.

The template creates two services: `web` and `api`. The frontend builds static assets and serves them with Caddy. The API validates a name, email, and message, returning a receipt without storing or emailing the submission. No database or external credentials are required. The API port, environment mode, and private hostname reference are preconfigured; no user-supplied variables are required.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| api | [WillRaphaelson/railway-react-static-api](https://github.com/WillRaphaelson/railway-react-static-api) (root: /api) | Worker |
| web | [WillRaphaelson/railway-react-static-api](https://github.com/WillRaphaelson/railway-react-static-api) (root: /web) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | api | 3001 |
| `NODE_ENV` | api | production |
| `API_PORT` | web | 3001 |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** JavaScript, TypeScript, HTML

[View on Railway →](https://railway.com/deploy/static-hosting-react-api)
