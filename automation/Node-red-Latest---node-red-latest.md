# Deploy Node-red Latest on Railway

Node-RED latest with persistent storage. Flows survive redeploys.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/node-red-latest)

## About

Node-RED is a low-code, flow-based programming tool for wiring together APIs, devices and online services through a visual browser editor. This template deploys Node-RED with a password-protected editor and a persistent volume, so your flows survive every redeploy.

This template deploys a single service: a Node-RED instance built from the official `nodered/node-red` image, with a startup script that secures the editor automatically.

On every start, the container:

- Fixes the ownership of the `/data` volume so Node-RED can write to it.
- Applies the bundled `settings.js` and installs the declared nodes.
- Seeds `flows.json` only on first boot, so flows you create in the editor are never overwritten.
- Protects the editor with the `admin` user, using the password from `ADMIN_PASSWORD` or a randomly generated one.

After deployment:

1. Set the `ADMIN_PASSWORD` variable on the service (recommended). Without it, a new random password is generated on every deploy and printed to the deploy logs, inside the `NODE-RED ADMIN CREDENTIALS` block.
2. Make sure a volume is mounted at `/data` so your flows and credentials persist.
3. Open the service's public domain and log in with the username `admin` and your password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| node-red-railway-template | [moises-paschoalick/node-red-railway-template](https://github.com/moises-paschoalick/node-red-railway-template) | Worker |

**Category:** Automation · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/node-red-latest)
