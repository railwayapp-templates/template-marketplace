# Deploy RSSHub on Railway

Generate RSS feeds from almost any website or service

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rsshub-2)

## About

[RSSHub](https://github.com/DIYgod/RSSHub) is an RSS feed generator: it turns websites, social networks and services that have no feed into RSS and Atom feeds you can read in any reader.

This template runs the official `diygod/rsshub` image. It is stateless and uses an in-memory cache, so no volume or database is needed. Feed URLs follow the pattern `https:///`; see the RSSHub docs for the list of routes. Some routes need extra keys (for example a Twitter or Pixiv token), which you can add as service variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RSSHub | `diygod/rsshub` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/rsshub-2)
