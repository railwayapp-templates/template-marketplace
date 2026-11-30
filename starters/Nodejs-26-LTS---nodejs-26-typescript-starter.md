# Deploy Node.js [26 LTS] on Railway

[Nov'26] Minimal Node.js web app, fast & one-click deploy.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nodejs-26-typescript-starter)

## About

A minimal Node.js 26 LTS and TypeScript 7 HTTP service with no framework. It binds PORT on 0.0.0.0, answers GET / with an endpoint list, GET /health with {"status":"ok"} plus uptime, and GET /echo for a quick round-trip. It shuts down gracefully on SIGTERM and SIGINT, needs zero environment variables, and deploys as one separate standalone service, so you can switch or upgrade Node with minimal config.

Deploying this template on Railway takes one service and no database, volume, or required variables. Railway's Nixpacks builder auto-detects Node from .node-version and package.json — there is no Dockerfile — then runs the TypeScript build and starts the compiled server. Railway injects PORT, the service listens on it (8080 by default locally), and the /health endpoint is wired as the Railway healthcheck. A public domain is generated on deploy, so the service is reachable over HTTPS with no extra setup.

Verified locally on 2026-11-06 with Node 26.13.0: npm install was clean, npx tsc --noEmit reported 0 errors, npm run build succeeded, and the built server answered GET / 200, GET /health 200, GET /echo?message=hi 200, and GET /echo 400, then exited 0 on SIGTERM. Live verified on Railway on 20 November 2026: a fresh deploy passed on the first attempt, with the healthcheck, root, and echo endpoints all responding correctly. The test project was deleted afterwards.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | [ninja-templates/nodejs-26-typescript-starter-railway](https://github.com/ninja-templates/nodejs-26-typescript-starter-railway) | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/nodejs-26-typescript-starter)
