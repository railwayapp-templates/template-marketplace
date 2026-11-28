# Deploy Node-RED on Railway

Low-code flow editor for wiring together devices, APIs and services

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/node-red-4)

## About

[Node-RED](https://github.com/node-red/node-red) is a flow-based, low-code tool for wiring together hardware devices, APIs and online services in a browser editor.

This template runs the official `nodered/node-red:latest` image with a persistent volume at `/data`, so flows, credentials and installed nodes survive redeploys. The editor is protected: sign in as `admin` with the random `NODE_RED_PASSWORD` generated into the service variables (read it in the Variables tab). HTTP endpoints you build with HTTP-in nodes are public by design.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Node-RED | `nodered/node-red:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `NODE_RED_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'printf "%s" "const b=require(\"/usr/src/node-red/node_modules/node-red/settings.js\");b.adminAuth={type:\"credentials\",users:[{username:\"admin\",password:require(\"/usr/src/node-red/node_modules/bcryptjs\").hashSync(process.env.NODE_RED_PASSWORD,8),permissions:\"*\"}]};module.exports=b;" > /tmp/settings.js; cd /usr/src/node-red; exec npm start -- --userDir /data --settings /tmp/settings.js'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/node-red-4)
