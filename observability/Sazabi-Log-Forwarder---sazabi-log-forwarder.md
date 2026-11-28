# Deploy Sazabi Log Forwarder on Railway

Send deploy and HTTP logs to Sazabi with zero code changes.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sazabi-log-forwarder)

## About

Sazabi Log Forwarder sends the deploy logs and HTTP logs of every service in your Railway environment to Sazabi, with no code changes. It runs as one extra service, reads logs from Railway's API, and forwards them to Sazabi over OpenTelemetry (OTLP/HTTP).

Railway has no log drain, so the forwarder runs inside your project. It subscribes to deploy logs for the whole environment, including services you add later, and to HTTP logs for every service with a public domain. Each log carries service, environment, project, and deployment attributes. HTTP 5xx responses become errors and 4xx become warnings. The forwarder has no public networking and no volume. You need two values: the intake URL of a Sazabi Railway log source, and a Railway account token. An account token can read every project in your Railway account; the forwarder only reads its own environment.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| sazabi-forwarder | `ghcr.io/sazabi/railway-forwarder:v0.1.1` | Worker |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `SAZABI_INTAKE_URL` | The intake URL of your Railway log source in Sazabi (Log sources → Railway). |

**Category:** Observability

[View on Railway →](https://railway.com/deploy/sazabi-log-forwarder)
