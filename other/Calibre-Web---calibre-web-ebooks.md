# Deploy Calibre-Web on Railway

Ebook library and reader with OPDS, Kobo sync, uploads and user accounts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/calibre-web-ebooks)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/calibre-web-ebooks?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=calibre-web)

[Calibre-Web](https://github.com/janeczku/calibre-web) is a web app for browsing, reading and downloading the ebooks in a Calibre library: search and filter by author, series, tag or language, read EPUB, PDF and comics in the browser, upload new books and edit their metadata and covers, keep shelves and reading status per user, and serve the library to ereader apps over OPDS or straight to a Kobo with its built-in sync. This template runs Calibre-Web 0.6.27 (the linuxserver.io image) on Railway with an empty library and your settings on a persistent volume, and an admin account set from your variables instead of upstream's default login.

Deploy, wait for the green check, and open the Railway domain. Sign in as `admin` with the generated `CALIBRE_ADMIN_PASSWORD`, which is on the service's Variables tab. The library is empty: click **Upload** in the top bar to add books (EPUB, PDF, MOBI, AZW3, CBZ and more), or copy an existing Calibre library onto the volume (see below).

**The default login is gone.** Upstream Calibre-Web starts with `admin` / `admin123`; this template sets the admin's name and password from `CALIBRE_ADMIN_USERNAME` and `CALIBRE_ADMIN_PASSWORD` before Calibre-Web first starts, and again on every start. To change the admin password, change the variable and redeploy; that is also the password reset.

**Your library and settings live on the volume at `/config`:** the Calibre library (books, covers and `metadata.db`) is `/config/books`, and Calibre-Web's users, shelves and settings are `/config/app.db`. Redeploys, restarts and upgrades keep them. Grow the volume in the service's settings as the library grows, and back it up with Railway's volume backups.

**An existing Calibre library:** stop using it in desktop Calibre, then replace the contents of `/config/books` with your library folder (the one holding `metadata.db`) using the Railway CLI, and restart the service. Calibre-Web reads it as it is.

**More users:** add them in Admin > Add New User, with the rights you want (download, upload, edit, delete). Sign-up from the login page and anonymous browsing are off; both can be turned on in Admin > Edit Basic Configuration > Feature Configuration.

**OPDS:** point your reader app (KOReader, Moon+ Reader, Librera, Panels, Chunky…) at `https://your-app.up.railway.app/opds` and sign in with a Calibre-Web user.

**Kobo sync:** turn it on in Admin > Edit Basic Configuration > Feature Configuration, then create a token in your user profile and follow Calibre-Web's Kobo instructions.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| calibre-web | [two-workspaces/calibre-web](https://github.com/two-workspaces/calibre-web) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone for logs and scheduled tasks, e.g. Europe/Berlin. |
| `PORT` | 8083 | Port Calibre-Web listens on. Do not change. |
| `CALIBRE_ADMIN_PASSWORD` | (secret) | Admin password, generated for you. It is applied on every start: change it here and redeploy to reset it. |
| `CALIBRE_ADMIN_USERNAME` | (secret) | Admin username. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/calibre-web-ebooks)
