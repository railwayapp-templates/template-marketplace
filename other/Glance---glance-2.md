# Deploy Glance on Railway

Self-hosted dashboard for feeds, weather, calendar and more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/glance-2)

## About

[Glance](https://github.com/glanceapp/glance) is a lightweight, self-hosted dashboard that gathers feeds, weather, calendar, releases, videos, Reddit, Hacker News and more on one page.

This template runs the official `glanceapp/glance` image. The image does not ship a config file, so the template's start command writes a small starter `glance.yml` (calendar, weather, Hacker News and two RSS feeds) and then starts Glance on port 8080. Glance is a read-only dashboard with no login, so it holds no secrets and needs no database or volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Glance | `glanceapp/glance` | Web service |

## Configuration

- **Start command:** `sh -c 'mkdir -p /app/config; echo "{server: {port: 8080}, pages: [{name: Home, columns: [{size: small, widgets: [{type: calendar}, {type: weather, location: \"London, United Kingdom\", units: metric}]}, {size: full, widgets: [{type: hacker-news, limit: 15}, {type: rss, title: Tech news, limit: 10, feeds: [{url: \"https://github.blog/feed/\", title: GitHub Blog}, {url: \"https://www.phoronix.com/rss.php\", title: Phoronix}]}]}]}]}" > /app/config/glance.yml; exec /app/glance --config /app/config/glance.yml'`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/glance-2)
