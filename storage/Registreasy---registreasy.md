# Deploy Registreasy on Railway

Private Docker registry with push and pull users and a web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/registreasy)

## About

Registreasy is a self-hosted private Docker image registry with exactly two accounts: `push` publishes and deletes images, `pull` only reads. It is the CNCF Distribution registry behind Nginx, with a web page that lists your repositories and tags and previews deletes before you confirm them.

This template runs the official `ghcr.io/dellarb/registreasy` image with a volume on `/data` for image layers and settings. Railway's domain serves it over HTTPS, and Registreasy reads the client address and scheme that Railway's proxy forwards, so plain `docker login`, `push` and `pull` work against `YOUR-RAILWAY-DOMAIN` with no extra TLS setup.

`PUSH_PASSWORD` and `PULL_PASSWORD` are generated per deployment. Find them on the Registreasy service's Variables tab, then:

```
docker login YOUR-RAILWAY-DOMAIN -u push
docker tag alpine:3.22 YOUR-RAILWAY-DOMAIN/example/alpine:demo
docker push YOUR-RAILWAY-DOMAIN/example/alpine:demo
```

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Registreasy | `ghcr.io/dellarb/registreasy:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | IANA timezone for the scheduled garbage collection window. |
| `PORT` | 5000 | Port Registreasy listens on. Must match the public domain port. |
| `PULL_PASSWORD` | (secret) | Password of the read-only pull account. Generated per deployment; clear it to allow anonymous pulls. |
| `PULL_USERNAME` | (secret) | Name of the read-only account. |
| `PUSH_PASSWORD` | (secret) | Password of the push account. Generated per deployment. |
| `PUSH_USERNAME` | (secret) | Name of the account that can push images and delete tags (must differ from PULL_USERNAME). |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/registreasy)
