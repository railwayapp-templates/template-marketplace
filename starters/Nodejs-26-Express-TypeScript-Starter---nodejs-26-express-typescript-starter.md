# Deploy Node.js 26 Express TypeScript Starter on Railway

Minimal Node.js 26 LTS + Express + TypeScript API, ready to deploy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nodejs-26-express-typescript-starter)

## About

A minimal Express API on Node.js 26 LTS and TypeScript 7. One service, no database, no volume, zero required variables. Verified locally on 2026-11-11 (install clean, typecheck 0 errors, build succeeds, all endpoints answer, exits 0 on SIGTERM). Live verified on Railway on 20 November 2026: a fresh deploy passed on the first attempt, with all endpoints responding correctly, and the test project was deleted afterwards. First-day cost is still untested.

Hosting is a single Railway service named app, built from the public GitHub repo on branch main with Nixpacks (no Dockerfile). Railway injects PORT, the app listens on 0.0.0.0, and the healthcheck is GET /health. The restart policy is ON_FAILURE with up to 10 retries, and public networking is on through an HTTP proxy on port 8080. There is no database, no volume, and no required variables, so a deploy needs no extra setup beyond clicking Deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | [AdeelAhmedKhan/nodejs-26-express-typescript-starter-railway](https://github.com/AdeelAhmedKhan/nodejs-26-express-typescript-starter-railway) | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript

[View on Railway →](https://railway.com/deploy/nodejs-26-express-typescript-starter)
