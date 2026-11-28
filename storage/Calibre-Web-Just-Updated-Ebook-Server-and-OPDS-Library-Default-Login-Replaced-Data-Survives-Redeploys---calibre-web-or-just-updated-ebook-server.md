# Deploy Calibre-Web | (Just Updated) Ebook Server and OPDS Library, Default Login Replaced, Data Survives Redeploys on Railway

Calibre-Web ebook server and OPDS library, admin login, data kept

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/calibre-web-or-just-updated-ebook-server)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the library is created on a volume, the admin password is generated, public registration and anonymous browsing are off, and the server binds Railway's port. Calibre-Web is the open-source web reader and OPDS server for a Calibre ebook library: browse, search, read in the browser, download, send to an e-reader and sync to Kobo or any OPDS app.

This template runs one service, **calibre-web** (the LinuxServer.io image, with a volume at `/config` holding the settings database and an empty Calibre library at `/config/library`), so books, shelves, users and settings survive redeploys.

**Upstream starts open, this template does not.** A fresh Calibre-Web signs in as `admin` with a published default password and opens on a setup screen that asks for a library path. The wrapper creates an empty library (upstream's own `metadata.db`), points the app at it, replaces the default password with `ADMIN_PASSWORD` on every start, and keeps public registration and anonymous browsing off. The container refuses to start if `ADMIN_PASSWORD` is empty or shorter than 12 characters. It also writes Railway's injected `PORT` into the app's port setting, which upstream otherwise fixes at 8083, so the healthcheck and the public domain reach the same listener. Railway allows one volume per service, so the library sits under the config volume instead of a separate `/books` mount.

**Using it.** Open `https://YOUR_DOMAIN`, sign in as `admin` with `ADMIN_PASSWORD`, then upload books from the web UI (uploads are enabled for admin) or copy an existing Calibre library over the one in `/config/library`. Add reader accounts under Admin, Users. The OPDS feed is at `/opds/` with the same login. Ebook conversion needs Calibre's binaries, which this image leaves out; reading, downloading, shelves, metadata editing and Kobo sync work without them. Upstream is Calibre-Web 0.6.27 on LinuxServer.io build 410.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `calibre-web` service)
- Private URL: `http://calibre-web.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `calibre-web` service; the user name is `admin`
- Auth: `GET /login` returns a form with a `csrf_token`; `POST /login` with `csrf_token`, `username=admin` and `password=$ADMIN_PASSWORD` answers `302` and sets the session cookie. A wrong password answers `401`. Browser and API calls then send that cookie. The OPDS feed `/opds/` takes HTTP basic auth with the same login and answers `401` without it. A write without a session answers `302` to `/login`, and a POST with no CSRF token answers `400`. Registration is off: `POST /register` answers `404`. Logins are throttled per user name (3 a minute); a throttled login answers `401`.
- Health: `GET /login` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| calibre-web | `ghcr.io/bon5co/calibre-web-railway:0.6.27@sha256:ebc13a966bfc2d76ca8787cb719e102f62e2b15b8ba829557b31b8febf91e98a` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/calibre-web-or-just-updated-ebook-server)
