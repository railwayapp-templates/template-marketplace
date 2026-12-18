# Deploy OpenRefine on Railway

Clean, transform and reconcile messy data in the browser, with a password

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openrefine)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openrefine?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=openrefine)

[OpenRefine](https://github.com/OpenRefine/OpenRefine) is a free, open-source tool for working with messy data: explore it with facets, clean and transform it, reconcile it against Wikidata or other services, and export the result. This template runs OpenRefine 3.10.1 on Railway behind a password, with your projects on a volume.

OpenRefine was written as a desktop app and has no accounts of its own, so anyone who can reach it can open, change and delete every project. This template puts a password prompt in front of all of it. Open the Railway domain and sign in with `REFINE_USERNAME` (default `admin`) and the generated `REFINE_PASSWORD` from the service's Variables tab. To change the password, edit the variable; Railway redeploys and the old one stops working.

Everyone who has the password shares the same workspace. OpenRefine has no per-user permissions, so give the password only to people who may see and edit all projects.

Projects, import history and settings live on the volume at `/data`. OpenRefine saves changed projects every two minutes and again when Railway stops the service for a redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenRefine | [two-workspaces/openrefine](https://github.com/two-workspaces/openrefine) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Web port. Keep this in sync with the public domain. |
| `REFINE_PASSWORD` | (secret) | Password for the sign-in prompt, 12+ characters. Change it here and redeploy. |
| `REFINE_USERNAME` | (secret) | Username for the sign-in prompt in front of OpenRefine. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics · **Languages:** Shell, Dockerfile, HTML

[View on Railway →](https://railway.com/deploy/openrefine)
