# Deploy Doory on Railway

Design posters, social posts and slides together in your browser.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/doory-canva-alternative)

## About

![Doory logo](https://raw.githubusercontent.com/shaongitbd/doory/main/frontend/src/assets/bunny-mark.webp)

Doory is an open source **browser-based design editor** and a self-hosted alternative to Canva. Make posters, social posts, stories, slides, invitations, resumes, thumbnails and business cards from a template or a blank page, then export PNG, JPG, SVG, PDF, MP4 or GIF. It has layers, animations, music, brand kits, real-time co-editing, comments, share links and a presenter mode, with no paid plan and no locked features. Doory is released under the Attribution Assurance License, an OSI-approved license that asks you to credit its author, and has about 2,700 GitHub stars after launching in October 2026. This template runs Doory 0.2.0 with PostgreSQL on Railway, with fonts, audio and ten starter templates installed on first boot and an admin account created for you. Canva Pro costs about $120–180 a year per person. Doory on Railway costs about $10/month for your whole team.

---

Design tools for social media and marketing are mostly hosted subscriptions that charge per person and keep your brand assets on their servers. Doory gives a team the everyday design workflow on infrastructure you control, at a flat cost.

**Editor.** Tools sit in a rail on the left, with a context toolbar for whatever you select. Layers, groups, alignment guides, snapping, rulers and several pages per design, each with its own size.

**Text and fonts.** Headings, curved text, effects, font pairings and lists, with the 100 most popular open-licensed fonts installed and room for your own.

**Photos.** Crop, masks, filters, background removal that runs in your browser, and upscaling. Add an Unsplash or Pexels key for stock photo search.

**Elements.** Shapes, lines, arrows, emoji, stickers and QR codes, plus an optional library of about 27,500 icons and illustrations.

**Motion and sound.** Enter, exit and emphasis animations, page transitions, CC0 music loops and sound effects, and voiceover recording. Export as video or GIF, or present.

**Together.** Share links that let people view, comment or edit, with an optional password. Pinned comments, version history and live co-editing.

**Brand kits.** Save your colors, fonts and logos so every design stays on brand.

**Guests welcome.** Visitors can design without an account, with work saved in their browser; signing up moves it to the server.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Doory | `ghcr.io/onepush-dev/doory:0.2.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Doory | 8080 | Port nginx listens on and Railway routes to (8080). |
| `SITE_URL` | Doory | - | Public HTTPS address of Doory, used in emails, CSRF checks and export URLs. |
| `CACHE_URL` | Doory | dbcache://doory_cache | Shared cache for all workers, stored in Postgres (dbcache). |
| `EMAIL_URL` | Doory | consolemail:// | SMTP server for emails; consolemail:// prints them to the log. |
| `LOG_LEVEL` | Doory | INFO | Log level of every Doory process. |
| `MEDIA_ROOT` | Doory | /app/media | Uploads, fonts, audio and models; on the /app/media volume. |
| `NUM_PROXIES` | Doory | 1 | Proxies in front of the API for rate limiting (the bundled nginx). |
| `DATABASE_URL` | Doory | - | Postgres connection string, referenced from the Postgres service. |
| `SECURE_COOKIES` | Doory | true | Send session and CSRF cookies over HTTPS only. |
| `WEB_CONCURRENCY` | Doory | 2 | Gunicorn API workers (2). |
| `DOORY_SYNC_AUDIO` | Doory | true | Install the bundled CC0 music loops and sound effects. |
| `DOORY_SYNC_FONTS` | Doory | true | Download the 100 most popular OFL fonts once on first start. |
| `DJANGO_SECRET_KEY` | Doory | (secret) | Django secret key, generated per deploy. Changing it signs everyone out and revokes MCP tokens. |
| `DOORY_ADMIN_EMAIL` | Doory | admin@example.com | Email of the admin account created on first start. |
| `DOORY_SYNC_ELEMENTS` | Doory | false | Install the 27k-element icon/illustration library on every start (off; ~130 MB). |
| `EXPORT_STORAGE_ROOT` | Doory | /app/exports | Scratch folder for server-side exports. |
| `SECURE_SSL_REDIRECT` | Doory | false | Off: Railway already forces HTTPS at the edge. |
| `CSRF_TRUSTED_ORIGINS` | Doory | - | Origins allowed to submit forms; the Railway public URL. |
| `DJANGO_ALLOWED_HOSTS` | Doory | - | Host names Django answers to: the Railway domain, localhost and Railway's healthcheck host. |
| `DOORY_ADMIN_PASSWORD` | Doory | (secret) | Password of the first admin account, generated per deploy. Only used when the account is created. |
| `DOORY_SEED_TEMPLATES` | Doory | true | Add the ten starter design templates (add-only). |
| `EXPORT_RENDER_PAGE_URL` | Doory | http://127.0.0.1:8080/render.html | Headless render page used by server-side image export (local nginx). |
| `POSTGRES_DB` | Postgres | railway | Database created on first start (railway). |
| `DATABASE_URL` | Postgres | - | Private connection string other services reference. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser name (postgres). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated per deploy. |

## Configuration

- **Healthcheck:** `/api/v1/health/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/media`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/doory-canva-alternative)
