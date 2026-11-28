# Deploy EmDash CMS on Railway

EmDash CMS blog on Node with SQLite, uploads volume and admin gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/emdash-cms-1)

## About

EmDash is a TypeScript CMS built on Astro, with passkey sign-in, a rich-text editor, a media library, scheduled publishing, full-text search, plugins, a REST API and an MCP server. This template runs EmDash 1.6.0 with its blog theme as a Node server, keeps all content and media on a Railway volume, and puts a password gateway in front of the admin panel and first-run setup.

The `EmDash App` service builds upstream's blog template on Astro's Node adapter and stores the SQLite database, uploaded media and sign-in sessions on one 5 GB volume at `/data`, so posts, images, users and passkeys survive restarts and redeploys. EmDash's built-in scheduler publishes scheduled posts inside the same process.

The `EmDash` service is a Caddy gateway and the only public service. A fresh EmDash lets the first visitor create the admin account, so the gateway asks for a generated password (`GATEWAY_USERNAME` and `GATEWAY_PASSWORD` on the `EmDash` service) before the admin panel and setup. The public site, media, search, RSS and token-authenticated API calls stay open.

After deploying: open the `/_emdash/admin` path on the `EmDash` service's domain, enter the gateway credentials, then run the setup wizard and create your passkey.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| EmDash | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |
| EmDash App | [tech-progress/railway-template-emdash](https://github.com/tech-progress/railway-template-emdash) (branch: release-v1) (root: /) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | EmDash | 8080 | Gateway listener; Railway's public domain and health check use it. |
| `GATEWAY_PASSWORD` | EmDash | (secret) | Generated password for the admin panel's browser prompt. Letters and digits, 16 or more. Share it only with people who edit the site. |
| `GATEWAY_USERNAME` | EmDash | (secret) | Username for the browser password prompt in front of the EmDash admin panel and first-run setup. |
| `EMDASH_APP_ADDRESS` | EmDash | - | Private address of the EmDash App service. |
| `GATEWAY_ADMIN_GATE` | EmDash | admin | admin: the prompt guards the admin panel and setup. setup: only the setup API, which EmDash closes itself once setup is done; editors then sign in with passkeys alone. |
| `GATEWAY_TRUSTED_PROXIES` | EmDash | 100.64.0.0/10 | Railway's edge range; the visitor address it reports is passed to EmDash for rate limits. |
| `HOST` | EmDash App | :: | Listen on IPv6 and IPv4 so Railway's private network reaches the site. |
| `PORT` | EmDash App | 4321 | Private Node listener the gateway forwards to; Railway's health check calls /_emdash/api/health on it. |
| `EMDASH_SITE_URL` | EmDash App | - | Public origin of the site. Passkeys, links and setup use it. Change it when you add a custom domain to the EmDash service, then redeploy. |
| `EMDASH_ENCRYPTION_KEY` | EmDash App | - | Generated key that encrypts secret plugin settings. Keep a copy outside Railway; a database restored without it cannot read those settings. |
| `EMDASH_TRUSTED_PROXY_HEADERS` | EmDash App | x-real-ip | Header the gateway sets to the visitor's address, used by EmDash's rate limits. |

## Configuration

- **Start command:** `/bin/sh -ec "printf %s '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' | base64 -d | gzip -dc >/tmp/gateway-start.sh; exec /bin/sh /tmp/gateway-start.sh"`
- **Healthcheck:** `/__gateway/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/_emdash/api/health`
- **Volume:** `/data`

**Category:** CMS · **Languages:** Astro, Shell, JavaScript, CSS, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/emdash-cms-1)
