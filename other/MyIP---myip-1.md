# Deploy MyIP on Railway

All-in-one IP toolbox: your IP, DNS leaks, speed, WebRTC and more checks

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/myip-1)

## About

[MyIP](https://github.com/jason5ng32/MyIP) is a self-hosted network toolbox. One page shows your public IP addresses and geolocation, and runs checks for DNS leaks, WebRTC leaks, connectivity to popular sites, speed, MTR, ping, whois and more.

This template runs the official `jason5ng32/myip:latest` image on port 18966. It needs no database, volume or login: open the generated URL and the tools work right away. Optional features (MaxMind GeoIP data, extra API keys, allowed domains, rate limits) are configured with environment variables, documented at docs.ipcheck.ing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MyIP | `jason5ng32/myip:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/myip-1)
