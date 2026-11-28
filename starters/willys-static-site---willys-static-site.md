# Deploy willys-static-site on Railway

Deploy and Host Willys, a static restaurant website with Caddy on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/willys-static-site)

## About

Willys is a fictional Italian-American restaurant website and a practical starting point for moving a static site to Railway. It includes a home page, menu, story, hours and visit page, printable menu, and a custom 404 page.

One Caddy service serves plain HTML, CSS, and original SVG artwork. Railway builds the included Dockerfile. No database, persistent volume, secrets, framework build, or runtime npm installation is required. The site listens on port 8080. The generated public domain lets you inspect it before configuring a custom domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| willys | [WillRaphaelson/willys-static-site](https://github.com/WillRaphaelson/willys-static-site) | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/willys-static-site)
