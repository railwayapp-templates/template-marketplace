# Deploy Halo on Railway

Powerful, easy-to-use open-source site builder, blog and CMS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/halo-2)

## About

[Halo](https://github.com/halo-dev/halo) is an open-source website builder and CMS for blogs, forums and product sites, with a plugin and theme system.

This template runs the official `halohub/halo:2.27` image with the built-in H2 database and a persistent volume at `/root/.halo2`, so posts, themes, plugins and settings survive redeploys. Until the setup wizard is completed the site root shows a 404 message: open `/system/setup` on your domain, create the admin account, then the site and `/console` work normally.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Halo | `halohub/halo:2.27` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.halo2`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/halo-2)
