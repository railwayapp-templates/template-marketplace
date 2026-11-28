# Deploy Ontime | (Just Updated) Event Rundown and Stage Timer with REST API, Password Set at Boot, Data Survives Redeploys on Railway

Ontime event rundown and stage timer with REST and WebSocket API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ontime-or-just-updated-event-rundown-and)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the password is generated for you. Ontime is a browser-based event rundown and stage timer used by live-event, broadcast, theatre and conference crews. One rundown drives the operator view and the screens the room sees: a stage timer, a countdown, a backstage view and a cuesheet, all kept in sync over WebSocket, with a REST API and a WebSocket API for automation (AGPL-3.0).

This template runs the official `getontime/ontime` image pinned by digest, with a volume on `/data` so rundowns, projects and settings survive redeploys. People use it as a self-hosted alternative to paid cue-and-timer SaaS for running a show from any browser on the network.

Ontime is a single Node.js server that serves the operator UI, the stage views and the APIs on one port. The image honours Railway's injected `PORT`, so no wrapper is needed. The template sets one variable, `SESSION_PASSWORD`, generated as a Railway secret at deploy time. With a password set, every UI route and every API call requires it: a browser asks for it on `/login`, and a client sends a Bearer token that is derived from it (the base64url SHA-256 of the password, no padding). Without that token, reads and writes both answer 401.

State lives under `/data` on a Railway volume: rundowns, project files, user settings and logs. Redeploys keep the same password and the same rundowns. Ontime's OSC input and output use UDP, which Railway does not route, so integrate over HTTP or WebSocket instead. Note that Ontime's `/api/` action routes are GET requests that change the running timer; they need the same token.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `ontime` service)
- Private URL: `http://ontime.railway.internal:8080`
- Credentials: the variable `SESSION_PASSWORD`, set on the `ontime` service
- Auth: send `Authorization: Bearer TOKEN` where TOKEN is the base64url (no padding) SHA-256 of `SESSION_PASSWORD`; a browser can pass the same TOKEN as the `token` cookie or `token` query parameter
- Health: `GET /login` returns 200 without credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ontime | `getontime/ontime:v4.15.1@sha256:3eae29c69a5744e6fb00d7ef226a39a919c392141503e2e06591c1f2759ed272` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SESSION_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ontime-or-just-updated-event-rundown-and)
