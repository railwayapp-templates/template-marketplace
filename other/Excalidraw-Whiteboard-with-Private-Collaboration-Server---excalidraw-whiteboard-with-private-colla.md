# Deploy Excalidraw Whiteboard with Private Collaboration Server on Railway

Hand-drawn whiteboard with live collab via your own room server, password.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/excalidraw-whiteboard-with-private-colla)

## About

Excalidraw is an open-source virtual whiteboard for sketching hand-drawn-style diagrams, wireframes and flowcharts, with shape libraries, export to PNG/SVG and live collaboration. This template runs the Excalidraw web app behind a password together with your own collaboration server, so live sessions do not go through excalidraw.com's room server.

The official Excalidraw image is a static web app that connects to excalidraw.com's public collaboration server. This template serves that web app through a small Caddy gateway that points the app's collaboration socket at your own site and forwards `/socket.io/` to a private Excalidraw Room service. The gateway also adds a password, so only people you share it with can open the app or use your room server.

Drawings are saved in each browser (local storage) and can be exported as `.excalidraw`, PNG or SVG files. There is no server-side drawing storage in this template.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Excalidraw Room | `excalidraw/excalidraw-room:sha-03ff435@sha256:2fe999f9be4379e3ee282fc45d75d84a691a6383dde33544514cc395287c7a70` | Worker |
| Excalidraw | [baranberkay96/excalidraw-railway](https://github.com/baranberkay96/excalidraw-railway) (branch: main) (root: /services/excalidraw) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Excalidraw Room | 3002 | Port of the collaboration server (private network only). |
| `NODE_ENV` | Excalidraw Room | production | Run in production mode. |
| `CORS_ORIGIN` | Excalidraw Room | - | Origin allowed to open sockets (the gateway proxies same-origin). |
| `PORT` | Excalidraw | 8080 | Port of the Excalidraw gateway. |
| `ROOM_UPSTREAM` | Excalidraw | - | Private address of the collaboration room server. |
| `EXCALIDRAW_PUBLIC` | Excalidraw | false | true: no password (anyone with the URL can use the app and your room server). |
| `EXCALIDRAW_PASSWORD` | Excalidraw | (secret) | Password for the site (12-72 characters). Share it with the people you draw with. |
| `EXCALIDRAW_USERNAME` | Excalidraw | (secret) | User name for the site's password prompt. |

## Configuration

- **Healthcheck:** `/`
- **Healthcheck:** `/_gateway/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Tags:** excalidraw, whiteboard, diagrams, collaboration, drawing · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/excalidraw-whiteboard-with-private-colla)
