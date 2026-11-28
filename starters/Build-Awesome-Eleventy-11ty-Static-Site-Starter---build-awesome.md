# Deploy Build Awesome | Eleventy (11ty) Static Site Starter on Railway

Eleventy blog starter: write Markdown, push to GitHub, the site rebuilds

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/build-awesome)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/build-awesome?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=build-awesome)

[Build Awesome](https://www.11ty.dev/), formerly Eleventy (11ty), is a simple static site generator: it turns Markdown and templates into plain HTML. This template is a small working site with pages and a blog. Railway builds it when you push, and Caddy serves the result.

One service, no database and no volume. Your content lives in Git, so there's nothing to back up on the server.

- **Built at deploy.** The Dockerfile runs the generator, then throws Node away. Only Caddy and your HTML stay running, so the site uses very little memory.
- **Real 404 pages.** A missing URL gets your `404` page with a proper 404 status.
- **Compressed.** Pages are served with zstd or gzip.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Website | [two-workspaces/build-awesome](https://github.com/two-workspaces/build-awesome) (root: /) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the site is served on - leave as is |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** Nunjucks, CSS, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/build-awesome)
