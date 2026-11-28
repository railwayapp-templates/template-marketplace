# Deploy NGINX Static Site Hosting on Railway

Host a static HTML, CSS and JS website on NGINX with HTTPS in one click.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nginx-static-site-hosting)

## About

![NGINX logo](https://nginx.org/nginx.png)

NGINX is the web server behind a large share of the internet, with **31,000+ GitHub stars** on its open-source repo. This template serves your static HTML, CSS, JavaScript and images from NGINX on Railway with HTTPS. Netlify and Vercel's paid plans start at $20/month — a static site on Railway typically costs well under $5/month, and you control the server config.

---

Static sites don't need much — a fast web server, HTTPS and a way to publish changes. Static hosting platforms make that easy, but their free tiers come with usage caps or non-commercial terms, and you can't change the server configuration.

On Railway, NGINX serves your files from an Alpine container with a public HTTPS domain, and every push to your fork redeploys. Because it's plain NGINX, you can add your own `nginx.conf` for redirects, caching headers or a single-page-app fallback.

**It serves files as they are.** There's no build step — put finished HTML, CSS and JS in `site/`. For React, Vue or Vite apps, build first and copy the output, or use a framework-specific template. Default NGINX settings don't redirect unknown routes to `index.html`, so add a config if your app uses client-side routing.

Typical cost: **under $5/month** on Railway for most static sites, within the $5 Hobby plan. Netlify Pro is $20/month, and Vercel's free Hobby plan is for non-commercial use only.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| site | [railwayapp-templates/nginx](https://github.com/railwayapp-templates/nginx) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port NGINX listens on (80). Railway routes the public domain here. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Tags:** html, website · **Languages:** HTML, CSS, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/nginx-static-site-hosting)
