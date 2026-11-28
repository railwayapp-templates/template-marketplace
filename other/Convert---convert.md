# Deploy Convert on Railway

Browser-based universal file converter, runs fully client-side

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/convert)

## About

[Convert](https://github.com/p2r3/convert) is a web app that converts files between a very wide range of formats directly in the browser.

This template runs the official `ghcr.io/p2r3/convert:latest` image, an nginx server with the prebuilt site. Conversions run in the visitor's browser, so no data is stored on the server and no volume is needed. Open the public URL and start converting.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Convert | `ghcr.io/p2r3/convert:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/convert)
