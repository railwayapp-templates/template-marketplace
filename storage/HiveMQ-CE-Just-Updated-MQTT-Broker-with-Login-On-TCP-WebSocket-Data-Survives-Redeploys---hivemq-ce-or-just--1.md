# Deploy HiveMQ CE | (Just Updated) MQTT Broker with Login On, TCP + WebSocket, Data Survives Redeploys on Railway

HiveMQ MQTT broker: login required, TCP + WebSocket, data persists

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hivemq-ce-or-just--1)

## About

**Built for an LLM agent to deploy and use.** There is no setup step and nothing to fill in: a 32-character broker password is generated at deploy time, anonymous clients are refused, and the contract below lists every address, variable name and the one script that proves it works.

HiveMQ Community Edition is an open-source MQTT broker from HiveMQ. It speaks MQTT 5 and MQTT 3.1.1 over TCP and WebSocket, keeps retained messages and persistent sessions on disk, and is used for IoT telemetry, device command channels and publish-subscribe messaging between services and agents.

This template runs one service, `hivemq`, built from the official `hivemq/hivemq-ce` 2026.5 image, pinned by digest, with one change: the stock image ships an extension that lets any client connect with any credentials, and this one removes it and installs the open-source HiveMQ File RBAC extension instead. The entrypoint writes the broker's user from `MQTT_USERNAME` and `MQTT_PASSWORD` on every boot, so a rotated password takes effect on the next deploy. The data volume is mounted at `/opt/hivemq/data`, so retained messages and sessions survive redeploys. The entrypoint runs as root only long enough to fix the ownership of the root-owned volume, then drops to the broker user and prints the owner it found. The JVM is capped to the container's CPU limit and to 65% of its memory.

MQTT over TCP is exposed on a Railway TCP proxy (port 1883). MQTT over WebSocket is exposed on the public HTTPS domain at `/mqtt` (port 8000). Services in the same project use the private address.

### Agent contract

- Public URL: MQTT over TCP at `MQTT_PUBLIC_HOST:MQTT_PUBLIC_PORT`; MQTT over WebSocket at `MQTT_WEBSOCKET_URL` (`wss://` plus the service's `RAILWAY_PUBLIC_DOMAIN` plus `/mqtt`, subprotocol `mqtt`).
- Private URL: `mqtt://hivemq.railway.internal:1883`, exposed as `MQTT_PRIVATE_URL`.
- Credentials: user `admin` (set in the image; add a `MQTT_USERNAME` variable to the service to use another name), password in the `MQTT_PASSWORD` variable.
- Auth: MQTT username and password in the CONNECT packet. Anonymous clients and wrong passwords are refused. The TCP proxy does not terminate TLS, so use the private URL or the `wss` address for anything sensitive.
- Health: there is no HTTP health path (a TCP proxy and an HTTP healthcheck cannot share a service). Readiness is a successful authenticated MQTT connect.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hivemq | `ghcr.io/bon5co/hivemq-ce:2026.5@sha256:cae8d2c71c963bb63315544d1931b52a3612dbf02f042dd9a93a50382965b07d` | TCP service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MQTT_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 1883
- **Volume:** `/opt/hivemq/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/hivemq-ce-or-just--1)
