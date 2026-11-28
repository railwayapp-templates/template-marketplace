# Deploy Drawnix | (Just Updated) Open-Source Whiteboard, Mind Map and Flowchart Editor, Excalidraw Alternative on Railway

Drawnix open-source whiteboard: mind maps, flowcharts, infinite canvas

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/drawnix-or-just-updated-open-source-whit)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields and nothing to configure. Drawnix is an open-source whiteboard: infinite canvas, free drawing, mind maps, flowcharts, shapes and images, built on the Plait framework (MIT). It runs entirely in the browser, so a deploy gives a team a private, always-on whiteboard at its own URL with no account and no database.

This template runs Drawnix v0.4.1 from a wrapper image over the official `pubuzhixing/drawnix` image, pinned by digest. People use it as a self-hosted Excalidraw or draw.io alternative for sketches, architecture diagrams, mind maps and meeting boards.

Drawnix is a static web app: the server only delivers files, and every drawing lives in the browser of the person who made it (autosaved to local storage, exported as a `.drawnix` file, PNG, SVG or JSON). That is why the template has no volume and no variables: there is no server-side state to lose on a redeploy. The upstream image serves from a shell-less busybox server on a fixed port 80, which cannot follow Railway's injected `PORT`. The wrapper copies the built site into nginx instead, which listens on `PORT` over IPv4 and IPv6, compresses the JavaScript bundles (1.4 MB to 0.45 MB for the largest), caches content-hashed assets for a year, answers `/healthz` and falls back to the app shell for unknown paths. The `canonical` and `hreflang` tags that point at drawnix.com are removed from the page, so your copy does not name another site as its canonical.

There is no login. Anyone who has the URL can open the whiteboard, so keep the domain private or put an authenticating proxy in front of it if the boards are sensitive.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `drawnix` service)
- Private URL: `http://drawnix.railway.internal:8080`
- Credentials: none; the service has no accounts and no variables
- Auth: none. Drawings are stored in the user's browser, never on the server, so no request to this service changes server state.
- Health: `GET /healthz` returns 200 with the body `ok`

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| drawnix | `ghcr.io/bon5co/drawnix-railway:latest@sha256:aa82c3c880e0e7db3be48bb261b2318aab3b93dad2e67aec5a3777bd3dbc3858` | Web service |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/drawnix-or-just-updated-open-source-whit)
