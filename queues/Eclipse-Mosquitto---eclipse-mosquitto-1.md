# Deploy Eclipse Mosquitto on Railway

Password-auth MQTT broker with dashboard, TCP, and WebSockets.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/eclipse-mosquitto-1)

## About

[Eclipse Mosquitto](https://mosquitto.org/) is the MQTT broker used by devices and backend services to publish and subscribe to messages. This template runs Mosquitto 2.1.4 with password authentication, a volume for retained messages and sessions, MQTT on a TCP proxy, and MQTT over WebSockets on the public domain.

Anonymous clients are refused. One user is created from service variables on every start. Retained messages and persistent sessions are stored on a volume at `/mosquitto/data`. A small gateway on the public domain serves the dashboard and `/healthz`, and passes WebSocket upgrades through to the broker.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mosquitto | [the-can-opener/eclipse-mosquitto-railway](https://github.com/the-can-opener/eclipse-mosquitto-railway) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | HTTP port for the dashboard, /healthz, and /mqtt. |
| `MQTT_URL` | - | Broker URL for other services in this environment. |
| `MQTT_PASSWORD` | (secret) | Password rewritten on every start. A new one is generated for each deploy. |
| `MQTT_USERNAME` | (secret) | Broker user. Letters, digits, and . _ @ -. |
| `MQTT_DASHBOARD` | true | Serve the built-in dashboard on the public domain. Set false to leave / as a status page. |
| `MQTT_PUBLIC_URL` | - | Plain MQTT from outside Railway through the TCP proxy. |
| `MQTT_WEBSOCKET_URL` | - | Encrypted MQTT over WebSockets. |
| `MQTT_DASHBOARD_PATH` | /dashboard | Path of the dashboard on the public domain. |
| `MQTT_MAX_CONNECTIONS` | -1 | Per-listener connection cap. -1 is unlimited. |
| `MQTT_DASHBOARD_TRUST_HEADER` | - | When set, the dashboard is served only if this request header is present. Leave empty to keep the dashboard open. |
| `MQTT_DASHBOARD_TRUST_SECRET` | (secret) | When set, the trust header must equal this value. Leave empty. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 1883
- **Volume:** `/mosquitto/data`

**Category:** Queues · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/eclipse-mosquitto-1)
