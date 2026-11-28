# Deploy Chronos | (Just Updated) Time-Series Forecasting API, Zero-Shot Quantile Forecasts, API Key Pre-Set on Railway

Amazon Chronos-2 time-series forecasting API, zero-shot quantiles, CPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chronos-or-just-updated-time-series-fore)

## About

Amazon Chronos-2 is an open pretrained time-series foundation model: it forecasts a series it has never seen, with no training and no per-series fitting, and returns quantiles instead of one number. This template serves Chronos-2 and the two Chronos-Bolt sizes behind one authenticated JSON API: post a history, get back a median and quantile forecast, optionally with past and future covariates. The weights are already inside the image, an API key is generated for you at deploy, and everything runs on CPU.

This template runs `chronos-forecasting` 2.3.2 (Amazon Science, the newest release at build time) with PyTorch on CPU behind a small FastAPI server. `POST /v1/forecast` takes `series` (each with `values`, oldest first, `null` for a gap), `prediction_length`, and optionally `quantiles`, `model` (`chronos-2`, `chronos-bolt-small` or `chronos-bolt-base`), `start` plus `freq` for timestamps, and, for Chronos-2, `past_covariates`, `future_covariates` and `cross_learning`. The response carries `median`, a `quantiles` map and `timestamps` per series. `GET /v1/models` lists the models. Chronos-Bolt forecasts at most 64 steps and answers `422` above that; Chronos-2 forecasts up to 1024.

The weights are baked into the image, so the first request is answered from disk and no model download hides inside a request that Railway's edge would abandon after five minutes. The service sizes its PyTorch thread pool from the container's own CPU quota instead of the host's core count, handles one request at a time so memory stays bounded, and caps one request at 2,000,000 values in total.

**Measured on Railway, 8 vCPU, 8 GB container, Chronos-2 unless stated:** one series of 512 points and a 24-step horizon took **0.06 s** (Chronos-Bolt small 0.09 s, Bolt base 0.17 s); 20 series of 1000 points took **0.53 s**; 100 series of 2000 points and a 96-step horizon took **6.5 s**; 256 series of 4000 points and a 256-step horizon took **35.3 s**; and the largest request the service accepts, 100 series of 20,000 points (2.0 million values), took **26.8 s**. Every one finished far inside the five minute edge limit. The model loads in about 3.5 s after the container starts, and the process peak resident memory after those requests read **4.5 GB** (`peak_rss_mb` on `/health`).

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `chronos` service)
- Private URL: `http://chronos.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `chronos` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once the model is loaded (503 while it loads)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| chronos | `ghcr.io/bon5co/chronos-railway:1.0.1@sha256:79e2245763a7e97a8314a2787ccb3752fe9fb8e53a76d232d27aa9d3cedb4d56` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/chronos-or-just-updated-time-series-fore)
