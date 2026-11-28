# Deploy Opengist on Railway

Opengist — self-hosted Git-powered pastebin for code snippets

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opengist-1)

## About

Opengist is a self-hosted pastebin powered by Git — an open-source alternative to GitHub Gist. Create code snippets and notes as gists, each one a real Git repository you can clone, pull, and push over HTTP. One-click deploy creates a single Go service with a persistent volume and no companion database: gists, users, and settings live in SQLite on the volume. After deploy, open the public URL and register — the first account created becomes the admin. There is no setup wizard and no email step.

Hosting Opengist on Railway keeps your snippets on your own volume instead of a SaaS. The deployment is a single always-on Go service: the wrapper maps Railway's injected `PORT` onto Opengist's HTTP port on every boot (upstream ignores generic `PORT`), derives the public URL at boot from the live Railway domain, and seeds a stable session secret from the deploy form. The deploy form has one generated field and nothing to type. Signup stays open by default — disable it under Admin → Configuration once your users are in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| opengist | [INAPP-Mobile/opengist](https://github.com/INAPP-Mobile/opengist) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `OG_SECRET_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opengist`

**Category:** CMS · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/opengist-1)
