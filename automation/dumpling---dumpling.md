# Deploy dumpling on Railway

Self-hosted backups of your postgres, on a schedule, to any S3 storage

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dumpling)

## About

![Dumpling](https://raw.githubusercontent.com/Root-101/dumpling/refs/heads/main/docs/design/brand/images/identity.png)

**Dumpling** backs up your databases on a schedule to the storage you choose. You draw what goes where on a canvas (a database, a storage and the backup between them) and Dumpling runs the database's own dump tool on that schedule and streams the dump to the storage, without touching the disk:

* 🧩 **Canvas** → Sources, destinations and the backups between them, connected by hand and saved in one go. A test run checks every flow first.
* 🐘 **Sources** → PostgreSQL today (up to the `pg_dump` of the image, 18 by default), over TLS by default.
* 🪣 **Destinations** → Any S3-compatible storage (AWS S3, MinIO, [feather-io](https://github.com/Root-101/feather-io)…), at the root of a bucket or in folders.
* ⏱️ **Backups** → Cron schedules in UTC and Run now; gzip or none; object keys with placeholders (`{db}/{yyyy}-{MM}-{dd}`); streamed in 16 MiB parts.
* 📊 **Monitoring** → The health of every backup with its last and next run, and a run log with the log of each run.
* 🗂️ **Workspaces** → Separate canvases for environments, clients or projects.
* 🖥️ **Web console** → In English and Spanish, times in UTC with your local time next to them.

👉 Full docs, the API, the restore guide and everything else you need are in the official [GitHub Repo](https://github.com/Root-101/dumpling).

![The pipeline editor of the console](https://raw.githubusercontent.com/Root-101/dumpling/refs/heads/main/docs/design/screens/07-canvas.png)

Hosting Dumpling on Railway provisions the whole thing out-of-the-box, as **a single service**:

1. The **Dumpling service**, one image with the backend, the web console it serves and `pg_dump`: one container, one port. It runs the schedules and the backups, and serves the API (under `/api`) and the console (everything else).
2. A **Railway volume** mounted at `/data` that holds its SQLite database (workspaces, sources, destinations, backups and the run log). No external database needed.

The service gets a public domain, where you sign in to the console. Railway's edge provides TLS.

📌 The service rests at around **15 MiB of RAM**, making it a very cheap way to back up the databases of your Railway project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dumpling | `ghcr.io/root-101/dumpling:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | The port of the running service |
| `JWT_SECRET` | (secret) | Secret key used to sign the JWTs |
| `TRUSTED_PROXIES` | 1 | Number of proxies in front of the service (Railway's edge), so the login lock and the rate limit see the client IP |
| `DUMPLING_ADMIN_USER` | (secret) | Admin username to access the console |
| `SECRETS_ENCRYPTION_KEY` | (secret) | Encrypts the secrets of the connections in the database. Changing it makes the stored keys unusable. |
| `DUMPLING_ADMIN_PASSWORD` | (secret) | Admin password to access the console |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/dumpling)
