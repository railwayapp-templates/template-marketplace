# Deploy kwant on Railway

Self-hosted team of AI bots in one Rust binary. Open source (AGPL-3.0).

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kwant-1)

## About

Official template from the maker of kwant (https://kwant.si, github.com/alexsergivan/kwant). Deploys kwant plus a headless browser service. After deploy, open the kwant service Variables tab, copy KWNT_API_TOKEN and sign in with it at your public domain.

kwant is a self-hosted team of AI bots shipped as one Rust binary. This template builds kwant from the official GitHub repository, attaches a persistent volume at /data for its state, exposes it on a public Railway domain, and runs a private headless Chrome service that kwant drives over the Chrome DevTools Protocol. A random API token is generated for you on deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| kwant | [alexsergivan/kwant](https://github.com/alexsergivan/kwant) (branch: main) (root: /docker) | Web service |
| browser | [alexsergivan/kwant](https://github.com/alexsergivan/kwant) (branch: main) (root: /docker) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8799 | Port the kwant server listens on. |
| `KWNT_DATA_DIR` | /data | Directory for kwant data; backed by the /data volume. |
| `KWNT_API_TOKEN` | (secret) | API token for signing in to kwant. Generated for you; copy it from the Variables tab. |
| `KWNT_SIGNIN_HINT` | Use the token Railway generated for kwant: open the kwant service's Variables tab on Railway and copy KWNT_API_TOKEN. | Hint shown on the kwant sign-in page. |
| `KWNT_ALLOWED_ORIGINS` | - | Allowed browser origin(s); defaults to your public domain. |
| `KWNT_BROWSER_CDP_URL` | - | Chrome DevTools URL of the private browser service. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Rust, TypeScript, JavaScript, HTML, Python, CSS, Shell, Dockerfile, Ruby, Makefile

[View on Railway →](https://railway.com/deploy/kwant-1)
