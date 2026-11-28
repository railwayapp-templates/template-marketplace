# Deploy Toonflow v2 AI Short Drama and Video Studio on Railway

Write scripts, storyboard and generate images and video on one canvas.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/toonflow-v2-ai-short-drama-and-video-stu)

## About

Toonflow is an open-source (MIT) AI studio for short dramas, animated comics and short videos: write scripts and storyboards, manage character and scene references, and generate images and video clips on one infinite canvas, using the model providers you choose. This community template runs Toonflow v2.0.8 behind a login on one HTTPS URL.

Toonflow v2 is a single Bun server that serves the web UI and the API, stores settings, plugins and projects as files, and calls language, image and video model APIs on your behalf. Upstream publishes no container image and its server has no login of its own; it tells you to put an authenticated reverse proxy in front. This template builds the v2.0.8 release from source, keeps it on Railway's private network, and puts Caddy with HTTP basic auth and a generated password in front of it. Settings, API keys, plugins and generated media live on a persistent volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Toonflow | [baranberkay96/toonflow-railway](https://github.com/baranberkay96/toonflow-railway) (branch: main) (root: /services/toonflow) | Database |
| Web | [baranberkay96/toonflow-railway](https://github.com/baranberkay96/toonflow-railway) (branch: main) (root: /services/web) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Toonflow | 3000 | Toonflow listen port (also set as TOONFLOW_SERVER_PORT); Railway health-checks / on it. |
| `TOONFLOW_DATA_DIR` | Toonflow | /app/data | Settings, provider keys, plugins and projects. Must stay the volume mount path. |
| `PORT` | Web | 8080 | Caddy port (public domain target); only /healthz answers without the login. |
| `TOONFLOW_BACKEND` | Web | - | Private host:port of the Toonflow service that all requests are forwarded to. |
| `BASIC_AUTH_PASSWORD` | Web | (secret) | Login password for the Toonflow UI and API. Generated; read it here. |
| `BASIC_AUTH_USERNAME` | Web | (secret) | Login name for the Toonflow UI and API (letters, digits, . _ @ -). |

## Configuration

- **Healthcheck:** `/`
- **Volume:** `/app/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Tags:** toonflow, ai-video, short-drama, storyboard, image-generation · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/toonflow-v2-ai-short-drama-and-video-stu)
