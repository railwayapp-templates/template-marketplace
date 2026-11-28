# Deploy Grav CMS on Railway

Fast Markdown CMS with no database, an admin panel and Redis cache.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grav-flat-file-cms)

## About

![Grav logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/grav-light.svg)

Grav is an open source **flat-file CMS**: every page is a Markdown file with YAML front matter, every setting is a YAML file, and there is no database to install, migrate or back up. It's built in PHP with Twig templates and Symfony components, has an admin panel for editing pages and media in the browser, and a package manager for hundreds of themes and plugins. Grav is MIT-licensed and has about 15,700 GitHub stars. This template runs Grav on Railway with a persistent volume that holds the whole site and Redis as a fast cache. It creates your admin account before the site goes public, so nobody can claim an unconfigured install, and the password is generated for each deploy. It's a lighter alternative to WordPress for blogs, docs and marketing sites, with fewer moving parts to secure and update. Hosting costs about $5–10/month on Railway.

---

Most small websites don't need a database. A blog, a documentation site or a company homepage is mostly text and images, and a flat-file CMS stores exactly that, as files. That makes Grav fast, easy to back up and easy to version with Git.

**Admin created before launch.** Grav normally shows a setup screen to whoever opens the URL first. This template creates the admin account from `GRAV_ADMIN_USER` and `GRAV_ADMIN_PASSWORD` before Apache starts listening, so the public URL never serves an unclaimed site.

**Seeded once, then yours.** The admin account, site title and cache settings are written on the very first boot. After that, the admin panel owns those files, so changing the variables later has no effect. Use the admin panel or edit the YAML files instead.

**Modular pages.** Build landing pages from reusable modular blocks, each a Markdown file with its own template, so layouts stay flexible without a page builder.

**Plugins for the basics.** Plugins add contact forms, sitemaps, SEO metadata and comments, all configured in YAML or the admin panel.

**Twig themes.** Themes are Twig templates with CSS, so a front-end developer can build or adjust one without learning a complex plugin API.

**Redis cache.** Grav caches compiled pages, Twig templates and configuration. This template points that cache at Redis, which keeps response times low and survives container restarts.

**Updates from the admin.** Grav's built-in package manager updates the core, themes and plugins from the admin panel, and because everything lives on the volume, updates persist across redeploys.

**Backups are just files.** Download a zip from the admin's backup tool or copy the `user` folder; restoring means unpacking it again.

**Fast by design.** Grav compiles pages once and serves them from cache, so a small container handles a surprising amount of traffic.

**Behind Railway's proxy.** HTTPS is handled at Railway's edge, and the wrapper configures Grav for the reverse proxy so links and redirects use your public URL.

Typical cost: **~$5–10/month** on Railway for Grav and Redis at small to medium traffic. Managed WordPress hosting usually costs more, and it still needs a database.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Grav | [gridalpha/grav-railway](https://github.com/gridalpha/grav-railway) | Web service |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Grav | 8080 | Port Apache listens on |
| `GRAV_ADMIN_USER` | Grav | (secret) | Administrator username, 3-16 lowercase chars |
| `GRAV_REDIS_HOST` | Grav | - | Redis host for the page cache |
| `GRAV_REDIS_PORT` | Grav | - | Redis port |
| `GRAV_SITE_TITLE` | Grav | Grav | Site title, seeded on first boot |
| `GRAV_ADMIN_EMAIL` | Grav | admin@example.com | Administrator address for password recovery |
| `GRAV_ADMIN_PASSWORD` | Grav | (secret) | Administrator password, set at first boot |
| `GRAV_REDIS_DATABASE` | Grav | 0 | Redis database number |
| `GRAV_REDIS_PASSWORD` | Grav | (secret) | Redis password |
| `REDISHOST` | Redis | - | Data panel alias, not read by server |
| `REDISPORT` | Redis | 6379 | Data panel alias, not read by server |
| `REDISUSER` | Redis | default | Data panel alias, not read by server |
| `REDIS_URL` | Redis | - | Private Redis connection string |
| `REDISPASSWORD` | Redis | (secret) | Data panel alias, not read by server |
| `REDIS_PASSWORD` | Redis | (secret) | Auth password, read by the server |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** CMS · **Languages:** Shell, Dockerfile, PHP, Go Template

[View on Railway →](https://railway.com/deploy/grav-flat-file-cms)
