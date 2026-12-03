# Deploy Node.js 26 on Railway

Node.js [Nov '26] (TypeScript/Express) Minimal Starter, Latest LTS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nodejs-26-typescript-starter)

## About

Deploy Node.js 26 LTS with TypeScript and Express on Railway. One service, the app alone, zero input at deploy. A minimal web application on the latest Node.js 26 LTS, with fast deploys from the official Node image.

The app runs as a single Railway service. It builds from a Dockerfile on the official node:26 image, compiles TypeScript with tsc, and serves on port 8080. No database, no volume, no variables to set.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | [ninja-templates/nodejs-26-typescript-starter-railway](https://github.com/ninja-templates/nodejs-26-typescript-starter-railway) | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/nodejs-26-typescript-starter)
