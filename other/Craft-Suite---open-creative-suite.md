# Deploy Craft Suite on Railway

Six open-source Rust/WASM creative apps: photo, RAW, PDF, vector, video.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-creative-suite)

## About

![PhotoCraft editing a photo in the browser](https://raw.githubusercontent.com/storytold/photocraft/HEAD/docs/images/photocraft-demo.jpg)

Craft Suite is six open-source creative apps, rewritten in Rust and compiled to WebAssembly, that run entirely in your browser: **PhotoCraft** (photo editing), **LightCraft** (RAW development), **PdfCraft** (PDFs), **VectorCraft** (vector graphics), **FilmCraft** (video editing) and **EffectCraft** (motion effects). Adobe Creative Cloud Pro is $69.99/month — host your own creative suite on Railway for about a dollar or two a month.

---

Browser-based WebAssembly apps need careful serving: the right MIME type for `.wasm`, compression, cache headers for hashed assets, and cross-origin isolation headers for advanced features. Getting any of these wrong breaks the apps silently.

On Railway, NGINX is preconfigured per each app's hosting notes — `application/wasm`, precompressed gzip, immutable caching for hashed files, COOP/COEP headers — and every app version is pinned at build time. The MCP relay is already wired to the apps on the same origin, with generated tokens.

**Your work is stored in the browser, per domain.** Projects live in the browser's local storage for the exact site address. Set your custom domain before you start real work, and export anything you care about — clearing browser data or changing domains loses it. The apps are young (versions 0.4–0.7), so expect rough edges compared with Adobe's tools.

Typical cost: **~$1–3/month** on Railway, since the server only serves static files. Adobe Creative Cloud Pro is $69.99/month, and Photoshop alone is $22.99/month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| craft-suite | [derekcheungsa/craft-suite-railway](https://github.com/derekcheungsa/craft-suite-railway) | Web service |
| craft-relay | [derekcheungsa/craft-suite-railway](https://github.com/derekcheungsa/craft-suite-railway) (root: server) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MCP_TOKEN` | (secret) | Bearer token Claude Desktop uses to reach the relay's MCP endpoint. Generated. |
| `BRIDGE_TOKEN` | (secret) | Token you paste into an app's Connect agent dialog to link it to the relay. Generated. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** JavaScript, TypeScript, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/open-creative-suite)
