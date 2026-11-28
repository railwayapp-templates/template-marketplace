# Deploy imgproxy on Railway

Fast on-the-fly image resizing server with signed URLs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/imgproxy-1)

## About

[imgproxy](https://github.com/imgproxy/imgproxy) is a fast and secure standalone server for resizing, converting and processing images on the fly. You give it a source image URL and processing options in the request path and it returns the result.

This template runs the official `ghcr.io/imgproxy/imgproxy:latest` image on port 8080. It is stateless, so there is no volume. So that your server is not an open image proxy for anyone on the internet, URL signing is on: the template generates a random hex `IMGPROXY_KEY` and `IMGPROXY_SALT` for you. You can find both in the service Variables tab. Requests without a valid HMAC signature are rejected with 403, so open `/health` to check the server is up. Use the key and salt to sign URLs from your app, following the [URL signature docs](https://docs.imgproxy.net/usage/signing_url).

You can restrict sources further by adding `IMGPROXY_ALLOWED_SOURCES` (comma-separated URL prefixes).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| imgproxy | `ghcr.io/imgproxy/imgproxy:latest` | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/imgproxy-1)
