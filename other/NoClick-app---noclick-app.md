# Deploy NoClick app on Railway

Your own NoClick dashboard, built on NoClick's TypeScript SDK

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/noclick-app)

## About

NoClick's app is the open-source web app built on NoClick's TypeScript SDK: a password-protected dashboard for your NoClick account, with its agents, users, connections, phone numbers, inboxes, apps, databases, storage, logs and usage. It keeps your NoClick secret key on its own server and signs you in with a password you choose.

This template runs the app as one container built from the repository's Dockerfile: a Node server with no storage of its own. The session is a signed cookie, and every screen reads your NoClick account through the app's server, which holds your key. You fill in two settings as you deploy, your NoClick secret key and a password to sign in with; the cookie-signing secret is generated for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| noclick-app | [noclickapp/noclick](https://github.com/noclickapp/noclick) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `APP_PASSWORD` | (secret) | The password you sign in to this app with: 12 characters or more |
| `SESSION_SECRET` | (secret) | Signs the sign-in cookie (generated) |
| `NOCLICK_API_KEY` | (secret) | Your NoClick secret key, from the developer console's API keys page |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** TypeScript, Python, CSS, JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/noclick-app)
