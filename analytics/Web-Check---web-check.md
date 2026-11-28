# Deploy Web-Check on Railway

All-in-one OSINT tool to analyse any website's DNS, SSL, headers and more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/web-check)

## About

[Web-Check](https://github.com/lissy93/web-check) is an all-in-one tool that shows what is publicly known about a website: IP and DNS records, SSL chain, headers, cookies, open ports, tech stack, security settings, performance and more.

This template runs the official `lissy93/web-check:latest` image. The server listens on Railway's PORT, so there is nothing to configure: open the public URL and enter any domain. A few checks use optional third-party API keys (for example Google Cloud, Shodan or BuiltWith); add them as service variables later if you want those checks, as listed in the project README.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Web-Check | `lissy93/web-check:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/web-check)
