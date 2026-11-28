# Deploy RSSHub RSS Feed Generator (Redis cache, Chromium) on Railway

RSS feeds for sites that have none, with an access key and Redis cache.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rsshub-rss-feed-generator-redis-cache-ch)

## About

RSSHub turns websites, social profiles, forums and release pages that have no feed into RSS, Atom or JSON feeds you can follow in any reader. This template runs RSSHub with a Redis cache, the Chromium-bundled image for JavaScript-heavy pages, and an access key that is always on.

RSSHub is a Node.js server with a large library of community-maintained routes: you request a path such as `/github/issue/DIYgod/RSSHub` and it fetches the source, builds a feed and caches it. Redis keeps the cache across restarts so sources are not hit on every reader refresh. The Chromium-bundled image lets routes that need a real browser render pages in the same container, without a separate browser service.

A public RSSHub without protection can be used by anyone as a fetching proxy. This template therefore always sets `ACCESS_KEY`: every feed URL must carry `?key=` or a per-route `?code=`. If the key is emptied or too short, feeds stay locked with a random key instead of opening up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RSSHub | [baranberkay96/rsshub-railway](https://github.com/baranberkay96/rsshub-railway) (branch: main) (root: /services/rsshub) | Web service |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | RSSHub | UTC | Time zone for dates in feeds (the image defaults to Asia/Shanghai). |
| `PORT` | RSSHub | 1200 | Port RSSHub listens on. |
| `NODE_ENV` | RSSHub | production | Production mode. |
| `REDIS_URL` | RSSHub | - | Redis on the private network (IPv4 and IPv6). |
| `ACCESS_KEY` | RSSHub | - | Required in every feed URL (?key=...). Under 16 characters locks all feeds with a random key. |
| `CACHE_TYPE` | RSSHub | redis | Cache feeds in Redis. |
| `DEBUG_INFO` | RSSHub | false | Hide debug details on the home page. |
| `NO_LOGFILES` | RSSHub | true | Log to stdout only (Railway logs). |
| `CACHE_EXPIRE` | RSSHub | 300 | Seconds a route's result is cached. |
| `DISALLOW_ROBOT` | RSSHub | true | Ask search engines not to index this instance. |
| `CACHE_CONTENT_EXPIRE` | RSSHub | 3600 | Seconds fetched article content is cached. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by RSSHub's cache. |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other · **Tags:** rsshub, rss, atom, feeds, aggregator · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/rsshub-rss-feed-generator-redis-cache-ch)
