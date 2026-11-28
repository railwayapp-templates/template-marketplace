# Deploy File Viewer on Railway

Browser-side previewer for Office, PDF, CAD and 3D files

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-file-viewer-preview-app)

## About

This template deploys File Viewer, an independent community packaging of flyfish-dev/file-viewer v3.3.4 (Apache-2.0), as one static site on Railway. It is not affiliated with or endorsed by File Viewer or flyfish-dev.

File Viewer is an Apache-2.0 browser previewer, and this template runs the unmodified upstream flyfishdev/file-viewer:3.3.4 static nginx image as one public service on port 8080.

Railway handles building the wrapper image, routing your domain to port 8080, running the health check on / and restarting the service if it stops.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| file-viewer | `ghcr.io/onepush-dev/file-viewer:3.3.4` | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-file-viewer-preview-app)
