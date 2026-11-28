# Deploy RSSHub | (Just Updated) RSS Feed Generator, Browser Routes Work, Key-Locked Instance on Railway

RSSHub RSS feed generator with Chromium, Redis cache, access key set

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rsshub-or-just-updated-rss-feed-generato)

## About

**Built for an LLM agent to deploy and use.** There is no manual deploy step and nothing to fill in: the access key and the cache password are generated at deploy time, the instance is locked to that key, the contract below lists every URL and variable name, and one working script reads a feed with the key and shows the same request refused without it. An agent reads its variables, runs the curl, and has an RSS feed generator it can query for hundreds of sites.

RSSHub is an open-source RSS feed generator: it turns sites that have no feed (social networks, forums, news, video and package sites) into RSS, Atom or JSON Feed on request. This template runs the official `chromium-bundled` image, so the routes that drive a headless browser work, with a Redis cache behind it.

This template runs two services: the official `diygod/rsshub` image, the `chromium-bundled` variant pinned by digest (it ships the Playwright Chromium that more than 120 routes need; the plain `latest` image has an empty browser cache and those routes fail with `Executable doesn't exist`), and **Redis** (private, password protected, volume at `/data`) used as the feed cache. RSSHub binds Railway's `$PORT`.

The instance is locked: `ACCESS_KEY` is generated, and every feed route answers 403 unless the request carries `?key=`. The home page and `/` stay open so Railway can health check it.

### Agent contract

- Public URL: `https://`, on the `rsshub` service (set `RSSHUB_URL` to it)
- Private URL: `http://rsshub.railway.internal:8080`
- Credentials: `ACCESS_KEY` on the `rsshub` service. The cache password is `REDIS_PASSWORD` on the `redis` service.
- Auth: append `?key=` to any feed URL. Add `&amp;format=json` for JSON Feed output.
- Health: `GET /` returns 200 with no key (`/healthz` needs the key)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:8.8.1-trixie` | Database |
| rsshub | `diygod/rsshub:chromium-bundled@sha256:237b078f282461255472b962806270e6aade5ee44c4b3cf5e30b5a15c18d4045` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `REDIS_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found && chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --appendfsync everysec --dir /data'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'export CACHE_TYPE=redis CACHE_EXPIRE=600 CACHE_CONTENT_EXPIRE=3600; cd /app && exec dumb-init -- npm run start'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/rsshub-or-just-updated-rss-feed-generato)
