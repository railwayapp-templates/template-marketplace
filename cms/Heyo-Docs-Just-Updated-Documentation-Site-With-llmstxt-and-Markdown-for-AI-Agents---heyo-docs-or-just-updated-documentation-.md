# Deploy Heyo Docs | (Just Updated) Documentation Site With llms.txt and Markdown for AI Agents on Railway

Heyo Docs documentation site, MDX, llms.txt, sitemap, Markdown API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/heyo-docs-or-just-updated-documentation-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the site URL is read from the Railway domain at boot, so the sitemap, `llms.txt`, RSS feed and canonical tags point at the real address from the first request. Heyo Docs is a themeable documentation site (MDX pages, navigation, search, OpenAPI reference pages) that also publishes every page as plain Markdown and an `llms.txt` index for AI agents.

This template runs one service, **heyo-docs** (a single Node process serving the prerendered site, the Markdown endpoints, `llms.txt`, `sitemap.xml` and `rss.xml`). The starter site and its content are compiled into the image, so there is no database and no volume to manage.

**The URL is rewritten at boot.** Heyo Docs bakes its site URL into the sitemap, `llms.txt`, RSS feed and canonical tags at build time, and Railway only assigns a domain after the first deploy. This template's image is built with a placeholder URL and rewrites it to `https://` plus the service's Railway domain when the container starts. To serve a custom domain, add a `SITE_URL` variable (for example `https://docs.example.com`) and redeploy.

**Publishing your own pages.** Content is compiled at build time. Fork the [wrapper repository](https://github.com/bon5co/heyo-docs-railway), replace the starter `content/index.mdx` and add pages as `.mdx` files, then point the Railway service at your fork.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `heyo-docs` service)
- Private URL: `http://heyo-docs.railway.internal:8080`
- Credentials: none, this is a public read-only site (no template variables to read)
- Auth: none; every page is public. Markdown for any page is at `/__heyo-docs/markdown/PAGE.md` (`/PAGE.md` redirects there), and `/llms.txt` indexes them
- Health: `GET /` returns 200

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| heyo-docs | `ghcr.io/bon5co/heyo-docs-railway:4.0.2@sha256:c34c63f02e2824ffd8f754c177009016417f5cc471ba9cc83d7d5c0dd5025e98` | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** CMS

[View on Railway →](https://railway.com/deploy/heyo-docs-or-just-updated-documentation-)
