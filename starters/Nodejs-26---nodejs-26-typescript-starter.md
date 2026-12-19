# Deploy Node.js 26 on Railway

Node.js [Dec '26] Patched | Node w/ Express - Minimal Starter Web Application, LTS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nodejs-26-typescript-starter)

## About

Node.js is the runtime behind a large share of the web, and Express
is the framework most Node developers reach for first. This template
deploys a small, working Node.js 26 web app with Express 5 and
TypeScript, with the versions stated on this page instead of left
for you to guess.

You deploy it with no input. There are no variables to fill in and
no database to configure first. The app comes up on a public HTTPS
URL with a landing page, a health endpoint, and a JSON API you can
build on.

The app runs as one Railway service. It builds from a Dockerfile on
the official node:26 image, compiles TypeScript to plain JavaScript,
and starts with node dist/index.js. Railway injects the PORT value
and the app reads it, defaulting to 8080 when nothing is set. It
binds to 0.0.0.0, so Railway can route public traffic to it without
extra setup.

The process stays up. It is a normal long lived Node server, so
WebSockets, timers, and streaming responses behave the way they do
on your own machine. When Railway stops the service, the app closes
its server cleanly on SIGTERM and SIGINT instead of dropping
connections mid request.

This is a starter, not a finished product. It gives you a correct,
current base: Express 5 routing, JSON body parsing, static file
serving, JSON error responses, and a health endpoint that Railway
already uses for its healthcheck. There is no database and no
authentication. You add those when your app needs them.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | [ninja-templates/nodejs-26-typescript-starter-railway](https://github.com/ninja-templates/nodejs-26-typescript-starter-railway) | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/nodejs-26-typescript-starter)
