# Deploy Homepage on Railway

Customizable self-hosted start page and service dashboard

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/homepage-2)

## About

[Homepage](https://github.com/gethomepage/homepage) is a modern, highly customizable application dashboard with integrations for over 100 services, configured through simple YAML files.

This template runs the official `ghcr.io/gethomepage/homepage:latest` image on port 8080 with a persistent volume at `/app/config`. On first start Homepage writes its default configuration files (`settings.yaml`, `services.yaml`, `bookmarks.yaml`, `widgets.yaml`) into the volume. The template sets `HOMEPAGE_ALLOWED_HOSTS` to your Railway domain so the dashboard loads over its public URL. Homepage has no login and no admin panel, so the dashboard is visible to anyone with the URL: do not put private links or API keys of sensitive services into it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Homepage | `ghcr.io/gethomepage/homepage:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/homepage-2)
