# Deploy Excalidraw on Railway

Self-hosted virtual whiteboard for diagrams and system design.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/excalidraw)

## About

Excalidraw is a virtual whiteboard with a hand-drawn look: architecture diagrams, wireframes, flowcharts and sequence sketches, drawn quickly and legibly. This template runs your own instance of the editor, so the tool lives on a URL you control instead of a third-party domain.

Excalidraw is a client-side application. The editor runs entirely in the browser, and by default your drawing is held in that browser's local storage — it is not uploaded anywhere, and the server here does nothing but serve the app.

That has two consequences worth understanding before you deploy.

**Your drawings are not stored on the server.** Clearing site data or switching machines loses them unless you export. Excalidraw exports to `.excalidraw`, SVG and PNG, and those files are the durable artefact. This is a feature if your reason for self-hosting is that diagrams should never leave the device; it is a surprise if you expected a shared document store.

**Live collaboration needs a second service.** The multiplayer rooms on excalidraw.com are powered by a separate WebSocket server, which this template does not deploy. Single-user drawing, export and import all work; real-time collaborative rooms do not.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| excalidraw-railway | [Amritasha/excalidraw-railway](https://github.com/Amritasha/excalidraw-railway) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PORT` | 80 |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/excalidraw)
