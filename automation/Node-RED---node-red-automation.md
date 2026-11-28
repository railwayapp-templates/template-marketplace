# Deploy Node-RED on Railway

nodered low-code flow automation: APIs, IoT, MQTT. Login on, flows saved.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/node-red-automation)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/node-red-automation?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=node-red-automation)

[Node-RED](https://nodered.org) is a low-code tool for wiring together APIs, devices and online services. You build flows in a browser editor by connecting nodes, and they run on the server around the clock. This template runs Node-RED 5 with the editor behind a login from the first start, and your flows and installed nodes kept on a volume.

One service, one volume. The image is the official `nodered/node-red` image with a small Railway layer on top: it hands the volume to Node-RED's user, turns the editor login on from two variables, and answers Railway's healthcheck. Everything Node-RED writes lives in `/data` on the volume: flows, credentials, the key that encrypts them, and nodes you install from the palette. It idles at about 80 MB of memory, and it ran on a 0.5 GB service through installing the dashboard, Telegram and email nodes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| node-red | `ghcr.io/two-workspaces/node-red:0b7386b` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for scheduled nodes, for example Europe/Berlin. |
| `PORT` | 1880 | Port of the editor and of your flows' HTTP endpoints. Do not change. |
| `NODE_RED_PASSWORD` | (secret) | Password for the editor login. Generated on deploy; replace it with your own if you like. |
| `NODE_RED_USERNAME` | (secret) | User name for the editor login. |
| `HTTP_NODE_PASSWORD` | (secret) | Optional. Password for HTTP_NODE_USERNAME. |
| `HTTP_NODE_USERNAME` | (secret) | Optional. With HTTP_NODE_PASSWORD, puts a login on everything your flows serve over HTTP (http-in endpoints, dashboards). Leave empty for public webhooks. |
| `NODE_RED_ENABLE_PROJECTS` | false | `true` turns on the Projects feature (flows in Git). |
| `NODE_RED_ENABLE_SAFE_MODE` | false | `true` starts Node-RED without running the flows, so you can fix a flow that crashes it. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/node-red-automation)
