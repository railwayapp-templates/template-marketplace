# Deploy Devr on Railway

Describe an app and Devr builds it. Open-source AI app builder for teams.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/devr)

## About

Devr is an open-source AI app builder for teams. Describe an app in plain words: Devr writes the brief, builds it, checks its work and publishes it, with sign-in, a database and file storage. You bring your own AI key and keep your code and data.

This template runs everything Devr needs: the Studio where people build apps, the app host that serves published apps, a background worker and a Postgres database. They are already connected, with HTTPS addresses and new random secrets for your copy. There is nothing to fill in before deploying.

When all four services are running:

1. Open the **studio** service, then **Variables**, and copy `SETUP_CODE`.
2. Open the studio's public address and create the admin account with that code.
3. Add an AI key (OpenRouter recommended; Anthropic and OpenAI work too) and describe your first app.

Keep a safe copy of the studio's `TEAM_SECRET_KEY`: it protects the keys you save in Devr. AI use is billed by your AI provider, and hosting by Railway.

Don't rename the services: they find each other, and their Dockerfiles, by name.

Using your own domain? Add it to the studio service, then set the studio's `PUBLIC_HOST` to that name and `STUDIO_URL` on the **apps** service to its full address.

Published apps share one address by default, which is only for apps from people you trust. To give each app its own address, see [the guide](https://github.com/devr-it/devr/blob/main/TEAM_MODE.md#give-each-app-its-own-address).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| apps | [devr-it/devr](https://github.com/devr-it/devr) (root: /apphost) | Web service |
| studio | [devr-it/devr](https://github.com/devr-it/devr) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| worker | [devr-it/devr](https://github.com/devr-it/devr) | Worker |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `TEAM_SECRET_KEY` | apps | (secret) |
| `TEAM_SECRET_KEY` | studio | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `TEAM_SECRET_KEY` | worker | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/health`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** TypeScript, JavaScript, Python, SCSS, Shell, CSS, Dockerfile, HTML, Vue, Mako, Astro, Svelte

[View on Railway →](https://railway.com/deploy/devr)
