# Deploy Omni-Tools | (Just Updated) Self-Hosted Online Tools: PDF, Image, Video, JSON and Text Utilities in the Browser on Railway

Omni-Tools self-hosted online tools: PDF, image, video, JSON, text

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/omni-tools-or-just-updated-self-hosted-o)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields and nothing to configure. Omni-Tools is a self-hosted collection of everyday online utilities: PDF tools (merge, split, compress), image and video tools (resize, convert, compress, trim), audio, text, JSON, CSV, list, time and number tools, with no ads and no tracking (MIT). Files are processed in the visitor's browser, so a deploy gives a team a private, always-on toolbox at its own URL with no account and no database.

This template runs Omni-Tools from a wrapper image over the official `iib0011/omni-tools` image (built from main after v0.7.0), pinned by digest. People use it as a self-hosted alternative to ad-supported online converters and to IT-Tools for compressing a PDF, converting an image, formatting JSON or trimming a video without uploading the file anywhere.

Omni-Tools is a static web app: the server only delivers files, and the tools run in the browser (WebAssembly for the PDF and video engines), so the files a person works on never reach the server. That is why the template has no volume and no variables: there is no server-side state to lose on a redeploy. The upstream image serves from stock nginx on a fixed port 80, which cannot follow Railway's injected `PORT`. The wrapper copies the built site into nginx instead, which listens on `PORT` over IPv4 and IPv6, compresses the JavaScript and WebAssembly bundles (the PDF engine goes from 5 MB to 2.1 MB on the wire), caches content-hashed assets for a year, answers `/healthz` and falls back to the app shell for client-side routes such as `/string/reverse`.

There is no login. Anyone who has the URL can use the tools, so keep the domain private or put an authenticating proxy in front of it if the instance should not be public.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `omni-tools` service)
- Private URL: `http://omni-tools.railway.internal:8080`
- Credentials: none; the service has no accounts and no variables
- Auth: none. Files are processed in the user's browser, never on the server, so no request to this service changes server state.
- Health: `GET /healthz` returns 200 with the body `ok`

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| omni-tools | `ghcr.io/bon5co/omni-tools-railway:latest@sha256:8774031834ccc07c4c06617ee19eeab5cd2611be1dc1470d6ec89e647f3ca602` | Web service |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/omni-tools-or-just-updated-self-hosted-o)
