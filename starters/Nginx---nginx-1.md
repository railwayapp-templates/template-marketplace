# Deploy Nginx on Railway

Official Nginx web server and reverse proxy, stable Alpine image

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nginx-1)

## About

[Nginx](https://github.com/nginx/nginx) is a fast, widely used web server, reverse proxy and load balancer.

This template runs the official `nginx:stable-alpine` image on port 80 and serves the default Nginx welcome page at your public URL. It is a starting point: to serve your own site or proxy to another Railway service, eject the template to your GitHub and add a Dockerfile that copies your files into `/usr/share/nginx/html` or your config into `/etc/nginx/conf.d/`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Nginx | `nginx:stable-alpine` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Starters

[View on Railway →](https://railway.com/deploy/nginx-1)
