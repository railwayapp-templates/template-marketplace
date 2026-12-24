# Deploy memos on Railway

A privacy-first, lightweight note-taking app.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/memos)

## About

Memos is a notes app that you host. You open it, type the thing before you forget it, and save. That's most of it. There are tags and search for when you need to dig that thing up again.

You're running two things here, the app and a PostgreSQL database where your notes live. They talk over Railway's private network, so the database doesn't have to be open to the internet.

After it deploys, open your link and make an account right away. The first account becomes the admin, so you want that to be you.

Then just write. It works in the browser, including the one on your phone, which is handy when an idea shows up while you're in line for coffee.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| memos | `neosmemo/memos:stable` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | memos | - | Railway will generate public url based on this. |
| `MEMOS_DSN` | memos | - | Database url of postgres instance |
| `MEMOS_MODE` | memos | prod | Sets the mode of the server, can be "prod" and "dev" |
| `MEMOS_PORT` | memos | 8081 | sets port where server will be live |
| `MEMOS_DRIVER` | memos | postgres | sets the database driver to be used by Memos |
| `MEMOS_METRIC` | memos | false | stop metric collection |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/opt/memos`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/memos)
