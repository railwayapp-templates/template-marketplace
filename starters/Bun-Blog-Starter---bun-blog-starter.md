# Deploy Bun Blog Starter on Railway

A Markdown blog on Bun with RSS, a sitemap and no dependencies.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bun-blog-starter)

## About

Bun Blog Starter is a small blog that turns Markdown files into a fast website. It runs on [Bun](https://bun.sh) with no dependencies, using Bun's built-in Markdown and YAML parsers, and serves pages, an RSS feed and a sitemap from a single server.

This template deploys the blog from the [alphasecio/bun-blog-starter](https://github.com/alphasecio/bun-blog-starter) repository. Railway builds it from the repo's Dockerfile on Bun 1.4.5, gives it a public HTTPS domain, and checks `/healthz` before sending traffic to a new deploy. Posts live in `content/posts/` as Markdown files with YAML frontmatter, and the about page is `content/about.md`.

The deployed service stays linked to the original repository. To write your own posts, open the service settings, find Upstream Repo under Source and click Eject. Railway copies the repo into your GitHub account, and every push to it redeploys the blog.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| blog | [alphasecio/bun-blog-starter](https://github.com/alphasecio/bun-blog-starter) (branch: main) | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `SITE_URL` | Public URL of the blog, used for canonical links, the feed and the sitemap. Defaults to the Railway domain; set it when you add a custom domain. |
| `SITE_TITLE` | Site title shown in the header, page titles and feed. Defaults to "My Bun Blog". |
| `SITE_AUTHOR` | Author name used in meta tags and the feed. |
| `SITE_DESCRIPTION` | Short description used on the home page, meta tags and feed. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, CSS, Dockerfile

[View on Railway →](https://railway.com/deploy/bun-blog-starter)
