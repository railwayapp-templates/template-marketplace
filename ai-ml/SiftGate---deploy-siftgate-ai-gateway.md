# Deploy SiftGate on Railway

Self-hosted AI gateway with scoped keys, budgets and audit

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-siftgate-ai-gateway)

## About

This template deploys SiftGate, an MIT-licensed self-hosted AI gateway, as one public Railway service with a persistent volume. It is independent community packaging of seanbabalala/SiftGate v2.14.0 (Copyright 2025 SiftGate Contributors), not affiliated with or endorsed by SiftGate.

SiftGate is an MIT-licensed AI gateway you run yourself, so provider keys, gateway keys, the SQLite database and the gateway config stay on a volume you control.

Railway runs the container, mounts the volume at /app/data, handles TLS on the public domain and restarts the service if the /live health check fails. Readiness is also available at /ready. Zero inputs are required at deploy: the dashboard password and session secret are generated for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| siftgate | `ghcr.io/onepush-dev/siftgate:v2.14.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `SIFTGATE_DASHBOARD_PASSWORD` | (secret) | Generated Dashboard login password, written to the config on first boot and then stored as a bcrypt hash; change it in the Dashboard afterwards |
| `SIFTGATE_DASHBOARD_SESSION_SECRET` | (secret) | Generated secret that signs Dashboard session tokens so logins survive restarts |

## Configuration

- **Healthcheck:** `/live`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-siftgate-ai-gateway)
