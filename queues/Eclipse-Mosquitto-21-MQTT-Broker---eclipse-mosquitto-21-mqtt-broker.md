# Deploy Eclipse Mosquitto 2.1 MQTT Broker on Railway

MQTT broker with password auth, TCP proxy, secure WebSockets and a volume.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/eclipse-mosquitto-21-mqtt-broker)

## About

Eclipse Mosquitto is the lightweight, open-source MQTT broker used by IoT devices, home automation and real-time apps to publish and subscribe to messages. This template runs Mosquitto 2.1 with password authentication, persistent sessions on a volume, MQTT through Railway's TCP proxy and encrypted MQTT over WebSockets on an HTTPS domain.

An MQTT broker on the internet needs authentication from the first second, a raw TCP endpoint for devices, a WebSocket endpoint for browsers, and persistence so retained messages and offline sessions survive restarts. This community template builds the official `eclipse-mosquitto` image (pinned by digest) with a start script that disables anonymous access, writes the password file from the service variables on every start, persists data on a Railway volume and listens on all IPv4 and IPv6 addresses. A small gateway on the HTTPS domain passes WebSocket connections to Mosquitto and answers Railway's healthcheck at `/healthz` by really logging in to the broker over MQTT.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mosquitto | [baranberkay96/mosquitto-railway](https://github.com/baranberkay96/mosquitto-railway) (branch: main) (root: /services/mosquitto) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the public domain gateway (WebSockets pass-through and /healthz). |
| `MQTT_URL` | - | Broker URL for Railway services (add the user and password in your client). |
| `MQTT_PASSWORD` | (secret) | MQTT password (12-128 chars), re-applied at every start. |
| `MQTT_USERNAME` | (secret) | MQTT user (letters, digits, . _ @ -). |
| `MQTT_PUBLIC_URL` | - | Plain MQTT from outside Railway through the TCP proxy. |
| `MQTT_WEBSOCKET_URL` | - | Encrypted MQTT over WebSockets (browsers, MQTT.js, most clients). |
| `MQTT_MAX_CONNECTIONS` | -1 | Maximum client connections per listener (-1 = unlimited). |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 1883
- **Volume:** `/mosquitto/data`

**Category:** Queues · **Tags:** mosquitto, mqtt, iot, message-broker, websockets · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/eclipse-mosquitto-21-mqtt-broker)
