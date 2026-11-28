# Deploy lovable-deployment-guide on Railway

Deploy and Host Lovable Deployment Examples with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lovable-deployment-guide)

## About

Deploy two small Launchpad apps that demonstrate the hosting paths used by newer TanStack Start and older React + Vite Lovable projects. These are purpose-built samples, not exports of a Lovable workspace.

The template creates two independent web services from one public repository. The server example uses Lovable's build configuration package and Nitro. The static example uses React + Vite and Railpack's static site serving. Both include a nested route for deployment checks.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| lovable-static | [WillRaphaelson/lovable-railway-deployment](https://github.com/WillRaphaelson/lovable-railway-deployment) (root: /apps/static) | Web service |
| lovable-server | [WillRaphaelson/lovable-railway-deployment](https://github.com/WillRaphaelson/lovable-railway-deployment) (root: /apps/server) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `VITE_RELEASE_LABEL` | lovable-static | Ready for launch |
| `HOST` | lovable-server | 0.0.0.0 |
| `RELEASE_LABEL` | lovable-server | Ready for launch |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `npm start`

**Category:** Other · **Languages:** TypeScript, HTML

[View on Railway →](https://railway.com/deploy/lovable-deployment-guide)
