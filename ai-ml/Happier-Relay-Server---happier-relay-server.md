# Deploy Happier Relay Server on Railway

Your own E2EE Happier relay to steer Claude Code and Codex from any device

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/happier-relay-server)

## About

Happier is an open-source, end-to-end encrypted app for running and steering coding agents such as Claude Code,
Codex and OpenCode on your own machines from your phone, desktop or browser. Its relay server syncs sessions,
messages and approvals between your devices. This template deploys your own relay with the web app included, keeps
its data on a volume, and closes sign-up as soon as your account exists. It is a community-maintained template and
is not affiliated with the Happier project.

The relay is a single Node.js server (Happier's light flavour) with an embedded SQLite database, serving the API, a
WebSocket channel for live updates, and the Happier web app on one port. Session content is encrypted on your
devices; the relay stores ciphertext. Agents keep running on your own computers, which connect out to the relay.

A stock relay on a public URL lets anyone who finds it create an account. This template keeps sign-up open only
until the first account exists, then restarts the server with sign-up switched off; your other devices still link to
your account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| happier | `ghcr.io/youssefsiam38/happier-railway:1.0.0@sha256:02d0c4a742b59df51e4d7eb9d81aba042fa1523441c319c4c7d2f79735065134` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3005 | Port the relay listens on; Railway routes to and health-checks it. Keep it. |
| `HAPPIER_WEBAPP_URL` | - | Where the web app is served (the same domain). Used for OAuth returns and links. |
| `HANDY_MASTER_SECRET` | (secret) | Signs auth tokens, generated. Changing it signs every device out (they sign in again with their keys). |
| `SIGNUP_ACCOUNT_LIMIT` | 1 | Sign-up stays open until this many accounts exist, then closes (restart). Raise it and redeploy to add people; 0 = always open. |
| `HAPPIER_PUBLIC_SERVER_URL` | - | The relay's public URL, put in QR codes and deep links. Your Railway domain; change it if you add a custom domain. |
| `HAPPIER_SERVER_TRUST_PROXY` | 100.64.0.0/10 | Railway's edge proxy range; lets rate limits see each client's real IP. Keep it. |
| `AUTH_ANONYMOUS_SIGNUP_ENABLED` | - | Optional. Setting true/false yourself overrides SIGNUP_ACCOUNT_LIMIT. |
| `HAPPIER_SENTRY_USE_CENTRAL_DSN` | - | Optional. 1 sends server crash reports to the Happier project's Sentry (off by default). |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/happier-relay-server)
