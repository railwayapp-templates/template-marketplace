# Deploy hunt4 on Railway

ZZQX marker description for template validation

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hunt4)

## About

ZZQX paragraph with raw html <b>markerbold</b> and <img src="x"> plus  and a normal phrase to satisfy the length requirement of two hundred fifty characters comfortably here.

Some about text.  and [link](javascript:window.__zzqx=4) and  plus filler words to increase length a little more.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| p-dlaD | `python:3-alpine` | Web service |
| Locomotive | `ghcr.io/brody192/locomotive:latest` | Worker |
| p | `alpine:3.20` | Worker |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `LOCOMOTIVE_RAILWAY_API_KEY` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'python -m http.server $PORT'`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/hunt4)
