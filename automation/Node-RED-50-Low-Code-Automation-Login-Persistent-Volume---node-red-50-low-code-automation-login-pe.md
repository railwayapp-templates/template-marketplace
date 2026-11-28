# Deploy Node-RED 5.0 Low-Code Automation (Login, Persistent Volume) on Railway

Flow-based automation editor with admin login, saved flows and nodes.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/node-red-50-low-code-automation-login-pe)

## About

Node-RED is a low-code programming tool for wiring together APIs, devices and online services in a browser-based flow editor. This template runs Node-RED 5.0 with an admin login that is always on, a persistent volume for flows, credentials and installed nodes, and safe defaults for a public URL.

Node-RED is a Node.js application: the editor and the flow runtime run in one process, and everything you build is stored in its user directory (`/data`): `flows.json`, encrypted credentials, context data and the nodes you install from the palette. On Railway that directory is a volume, so flows and installed nodes survive restarts and redeploys.

A fresh Node-RED has no editor login, which is dangerous on a public URL: anyone could run code on the server. This template always enables `adminAuth`: the start script turns `NODE_RED_USERNAME` and a generated `NODE_RED_PASSWORD` into a bcrypt hash at every start. Credentials in flows are encrypted with a generated `NODE_RED_CREDENTIAL_SECRET`. Projects (git integration) are off by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Node-RED | [baranberkay96/node-red-railway](https://github.com/baranberkay96/node-red-railway) (branch: main) (root: /services/node-red) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for schedules (inject nodes) and logs. |
| `PORT` | 1880 | Port Node-RED listens on. |
| `NODE_RED_PASSWORD` | (secret) | Editor login password (8-128 characters). Hashed with bcrypt at every start. |
| `NODE_RED_USERNAME` | (secret) | Editor login user name. |
| `NODE_RED_LOG_LEVEL` | info | Log level: fatal, error, warn, info, debug, trace. |
| `NODE_RED_HTTP_NODE_AUTH` | false | true = HTTP-in endpoints and dashboards also require the editor login. |
| `NODE_RED_ENABLE_PROJECTS` | false | Projects (git-based flow versioning). Off by default. |
| `NODE_RED_CREDENTIAL_SECRET` | (secret) | Encrypts credentials stored in flows. Never change it after the first start. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation · **Tags:** node-red, low-code, automation, iot, mqtt · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/node-red-50-low-code-automation-login-pe)
