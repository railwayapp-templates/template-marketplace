# Deploy SearXNG Private Metasearch + JSON API (Valkey Limiter) on Railway

Private metasearch for people and AI agents: JSON API, bot limiter.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/searxng-private-metasearch-json-api-valk)

## About

SearXNG is a free, open-source metasearch engine: it sends your query to Google, Bing, DuckDuckGo, Brave, Wikipedia and up to 200 other sources and merges the results, without tracking or profiling users. This template runs SearXNG with its JSON API enabled for AI agents and the bot limiter backed by Valkey.

> Community template, not affiliated with the SearXNG project.

SearXNG is a Python web app that queries search engines on behalf of its users. Hosting it means you get a private search page and a search API with no per-query fees, but your Railway IP does the searching: if bots or scripts use your instance heavily, the search engines answer with CAPTCHAs or block it.

This template therefore ships the full setup the SearXNG project recommends for an instance on the internet: the limiter (bot detection and rate limiting) with Valkey as its store, a generated secret key, the image proxy, and correct client-IP handling behind Railway's proxy. Services in the same Railway project, such as n8n, Open WebUI or your own agent, can use the JSON API over the private network without being rate-limited.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Valkey | `valkey/valkey:9.1.4-alpine3.24@sha256:56729e68bdda139cbd3f6a2538683dc3523325fc5711ea1a379938f1b37893f0` | Database |
| SearXNG | [baranberkay96/searxng-railway](https://github.com/baranberkay96/searxng-railway) (branch: main) (root: /services/searxng) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Valkey | (secret) | Password of the default user, generated at deploy (letters only, URL-safe). |
| `VALKEY_MAXMEMORY_MB` | Valkey | 64 | Memory cap for limiter counters in MB; old keys are evicted at the cap. |
| `PORT` | SearXNG | 8080 | HTTP port (public domain target and healthcheck). |
| `SEARXNG_METHOD` | SearXNG | GET | Form method for searches: GET (shareable URLs) or POST (queries kept out of logs and history). |
| `SEARXNG_SECRET` | SearXNG | (secret) | Secret key that signs image-proxy links and limiter tokens, generated at deploy (min. 16 characters). |
| `SEARXNG_LIMITER` | SearXNG | true | Block bots and rate-limit clients on the public domain. Keep on: search engines block instances that pass bot traffic. |
| `SEARXNG_THREADS` | SearXNG | 4 | Threads per process for concurrent searches (1-64). |
| `SEARXNG_WORKERS` | SearXNG | 2 | Web server processes (1-16). Each adds roughly 80-120 MB RAM. |
| `SEARXNG_BASE_URL` | SearXNG | - | Public URL of this instance. Change it when you add a custom domain. |
| `SEARXNG_VALKEY_URL` | SearXNG | - | Valkey connection for the bot limiter (private network). |
| `SEARXNG_API_FORMATS` | SearXNG | json,csv,rss | Output formats besides html: any of json, csv, rss. Empty = web page only. |
| `SEARXNG_CONTACT_URL` | SearXNG | - | Operator contact (https:// URL or mailto:you@example.com) sent to Wikipedia, Wikidata and OpenStreetMap, whose API policies require it. Replace with your own email or site. |
| `SEARXNG_IMAGE_PROXY` | SearXNG | true | Load result images through this instance so search engines don't see your visitors' IPs. |
| `SEARXNG_SAFE_SEARCH` | SearXNG | 0 | Default safe search: 0 off, 1 moderate, 2 strict (users can change it in preferences). |
| `SEARXNG_INSTANCE_NAME` | SearXNG | SearXNG | Name shown in the browser tab and page header. |
| `SEARXNG_LIMITER_PASS_IPS` | SearXNG | - | Optional. Comma-separated public IPs or networks that may use the API over the public domain without the limiter, e.g. your agent server. |
| `SEARXNG_LIMITER_BLOCK_IPS` | SearXNG | - | Optional. Comma-separated IPs or networks to block. |
| `SEARXNG_PRIVATE_NETWORK_UNLIMITED` | SearXNG | true | Let services in this Railway project (n8n, Open WebUI, agents) call the API over the private network without the limiter. |

## Configuration

- **Start command:** `/bin/sh -c 'M="${VALKEY_MAXMEMORY_MB:-64}"; case "$M" in ""|*[!0-9]*) echo "valkey-start: VALKEY_MAXMEMORY_MB=$M is not a number, using 64"; M=64 ;; esac; if [ "$M" -lt 16 ]; then M=16; fi; echo "valkey-start: maxmemory ${M}mb, no persistence (limiter counters only)"; exec valkey-server --port 6379 --requirepass "$REDIS_PASSWORD" --save "" --appendonly no --maxmemory "${M}mb" --maxmemory-policy allkeys-lru' valkey-start`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Tags:** searxng, search, metasearch, privacy, search-api · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/searxng-private-metasearch-json-api-valk)
