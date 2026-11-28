# Deploy NATS Server on Railway

High-performance messaging system with JetStream

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nats-server)

## About

[NATS Server](https://github.com/nats-io/nats-server) is a lightweight, high-performance messaging system for microservices, IoT and edge, with persistence through JetStream.

This template runs the official `nats:alpine` image with JetStream enabled and a persistent volume at `/data`. Client connections use the Railway private network on port 4222 and require the generated `NATS_TOKEN`. The public URL serves the monitoring endpoint (port 8222, `/healthz`, `/varz`).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NATS Server | `nats:alpine` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `NATS_TOKEN` | (secret) |

## Configuration

- **Start command:** `sh -c 'exec nats-server -js -sd /data -m 8222 --auth "$NATS_TOKEN"'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/nats-server)
