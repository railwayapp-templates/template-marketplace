# Deploy kwant + Laya on Railway

kwant AI bot team (AGPL-3.0) + Laya message router. Needs ~2 GB more RAM.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kwant-laya)

## About

Official template from the maker of kwant (https://kwant.si, github.com/alexsergivan/kwant). Deploys kwant plus a headless browser service and the Laya message router for smarter routing. Laya needs about 2 GB more RAM; for the lighter template without Laya, use https://railway.com/deploy/kwant-1. After deploy, open the kwant service Variables tab, copy KWNT_API_TOKEN and sign in with it at your public domain.

kwant is a self-hosted team of AI bots shipped as one Rust binary. This template builds kwant from the official GitHub repository, attaches a persistent volume at /data for its state, exposes it on a public Railway domain, and runs a private headless Chrome service that kwant drives over the Chrome DevTools Protocol, plus a private Laya message router (about 2 GB RAM) for smarter message routing. A random API token is generated for you on deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| laya | [alexsergivan/kwant](https://github.com/alexsergivan/kwant) (root: /docker) | Worker |
| browser | [alexsergivan/kwant](https://github.com/alexsergivan/kwant) (branch: main) (root: /docker) | Worker |
| kwant | [alexsergivan/kwant](https://github.com/alexsergivan/kwant) (branch: main) (root: /docker) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `LAYA_HOST` | laya | :: | Listen on all interfaces, including Railway private IPv6. |
| `PORT` | kwant | 8799 | Port the kwant server listens on. |
| `LAYA_URL` | kwant | - | Address of the Laya message router on the private network. |
| `KWNT_DATA_DIR` | kwant | /data | Directory for kwant data; backed by the /data volume. |
| `KWNT_API_TOKEN` | kwant | (secret) | API token for signing in to kwant. Generated for you; copy it from the Variables tab. |
| `KWNT_SIGNIN_HINT` | kwant | Use the token Railway generated for kwant: open the kwant service's Variables tab on Railway and copy KWNT_API_TOKEN. | Hint shown on the kwant sign-in page. |
| `KWNT_LAYA_MANAGED` | kwant | 0 | Use the separate Laya service instead of starting Laya inside kwant. |
| `KWNT_ALLOWED_ORIGINS` | kwant | - | Allowed browser origin(s); defaults to your public domain. |
| `KWNT_BROWSER_CDP_URL` | kwant | - | Chrome DevTools URL of the private browser service. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Rust, TypeScript, JavaScript, HTML, Python, CSS, Shell, Dockerfile, Ruby, Makefile

[View on Railway →](https://railway.com/deploy/kwant-laya)
