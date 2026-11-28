# Deploy ArchiveBox on Railway

Self-hosted web archiver: save pages as HTML, PDF, screenshots

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/archivebox-2)

## About

[ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) is a self-hosted internet archive: give it URLs, bookmarks or browser history and it saves each page as HTML, PDF, screenshot, media and more, so you keep a copy that cannot disappear.

This template runs the official `archivebox/archivebox:latest` image on port 5797 with a persistent volume at `/data` holding the index and every snapshot. An admin user is created on first start: the username is `admin` and the password is the generated `ADMIN_PASSWORD` variable on the service. Public index, public snapshots and anonymous adding are switched off, so only signed-in users can see or add anything. Open `/admin/` on your public URL and sign in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ArchiveBox | `archivebox/archivebox:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c "export ADMIN_USERNAME=admin PUBLIC_INDEX=False PUBLIC_SNAPSHOTS=False PUBLIC_ADD_VIEW=False && exec dumb-init -- /app/bin/docker_entrypoint.sh archivebox server --init 0.0.0.0:5797"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/archivebox-2)
