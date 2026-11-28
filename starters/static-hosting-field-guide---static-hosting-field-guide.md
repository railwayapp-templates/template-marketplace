# Deploy static-hosting-field-guide on Railway

Deploy React and Docusaurus static sites with a private Node.js form API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/static-hosting-field-guide)

## About

This example deploys a static React frontend, a separate Node.js API, and a Docusaurus documentation site.

Railpack builds the React frontend with Vite and serves its output through Caddy. The frontend proxies form requests to the API over Railway private networking. Docusaurus builds static documentation, with SPA fallback disabled so unknown documentation paths return HTTP 404.

The form API validates sample requests and returns JSON. It does not store submissions, send email, or log submitted fields. Add durable handling and abuse controls before collecting real messages.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| docs | [WillRaphaelson/railway-static-hosting-examples](https://github.com/WillRaphaelson/railway-static-hosting-examples) (root: /apps/docs) | Web service |
| web | [WillRaphaelson/railway-static-hosting-examples](https://github.com/WillRaphaelson/railway-static-hosting-examples) (root: /apps/web) | Web service |
| api | [WillRaphaelson/railway-static-hosting-examples](https://github.com/WillRaphaelson/railway-static-hosting-examples) (root: /apps/api) | Worker |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `RAILPACK_SPA_OUTPUT_DIR` | docs | build |
| `API_PORT` | web | 3000 |
| `PORT` | api | 3000 |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Start command:** `npm start`

**Category:** Starters · **Languages:** JavaScript, TypeScript, HTML

[View on Railway →](https://railway.com/deploy/static-hosting-field-guide)
