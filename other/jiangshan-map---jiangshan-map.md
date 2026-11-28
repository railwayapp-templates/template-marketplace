# Deploy jiangshan-map on Railway

Interactive historical atlas of China with timeline maps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jiangshan-map)

## About

Jiangshan Map is an interactive historical atlas of China spanning the Warring States period to the present. Explore evolving borders, ancient cities, administrative histories, famous landmarks, historical figures, and journeys through an intuitive timeline-driven web interface with bilingual content and shareable deep links.

Railway hosts the pre-built Docker image as a single public Nginx service. The deployment requires no database, worker, external service, or persistent storage, making it suitable for quick one-click access to the static atlas.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| jiangshan-map | `xiaosong233/jiangshan-map-railway:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PORT` | 80 |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/jiangshan-map)
