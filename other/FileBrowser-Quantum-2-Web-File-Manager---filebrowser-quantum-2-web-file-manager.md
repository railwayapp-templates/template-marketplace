# Deploy FileBrowser Quantum 2 Web File Manager on Railway

Web file manager on a volume: upload, share links, previews, login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/filebrowser-quantum-2-web-file-manager)

## About

FileBrowser Quantum is a fast, self-hosted web file manager: upload, organise, preview and share files from a browser, with users, permissions, search and share links. This template runs FileBrowser Quantum 2.0 (stable channel) on a Railway volume, with an admin account whose password is generated at deploy.

> Community template, not affiliated with the FileBrowser Quantum project.

FileBrowser Quantum is an actively maintained fork of the original File Browser (whose repository was archived in 2026), rewritten around a real-time index for instant search, richer previews (images, video thumbnails through ffmpeg, documents), share links with expiry and passwords, and WebDAV.

On Railway everything lives on one volume mounted at `/data`: your files in `/data/files`, the SQLite database in `/data/database` and the preview cache in `/data/cache`. A start script prepares the volume, writes FileBrowser's config from the template variables and runs FileBrowser as an unprivileged user. Sign-ups are off; the admin creates further users.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| FileBrowser | [baranberkay96/filebrowser-railway](https://github.com/baranberkay96/filebrowser-railway) (branch: main) (root: /services/filebrowser) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone for file times in logs, e.g. Europe/Berlin. |
| `PORT` | 8080 | HTTP port (public domain target and healthcheck). |
| `FILEBROWSER_SESSION_HOURS` | 12 | Hours a login session stays valid. |
| `FILEBROWSER_ADMIN_PASSWORD` | (secret) | Admin password, generated at deploy and re-applied on every start (12-72 characters, no spaces; anything else locks the admin). |
| `FILEBROWSER_ADMIN_USERNAME` | (secret) | Admin user name (letters, digits, . _ @ -). |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Tags:** filebrowser, file-manager, file-sharing, webdav, cloud-storage · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/filebrowser-quantum-2-web-file-manager)
