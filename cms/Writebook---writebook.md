# Deploy Writebook on Railway

Free book and docs publishing app from 37signals, one-click setup

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/writebook)

## About

Writebook is the free publishing app from 37signals, the makers of Basecamp and HEY. Write books, manuals, handbooks and documentation in Markdown, add picture pages and chapters, and publish them on the web, publicly or to invited readers only. It is MIT-licensed and runs as a single container with SQLite.

Writebook ships as one Docker image that runs the Rails app, its background jobs and Redis together, with its data in SQLite. This template runs the official, unmodified image behind Railway's HTTPS, on a volume mounted at /rails/storage. It fixes what breaks on Railway out of the box: volume permissions for the non-root app user, web and job process counts that would otherwise follow the host's CPU count, and the open first-run page that lets the first visitor become administrator. Your administrator account is created on first boot with a generated password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Writebook | [jean82290/writebook-railway](https://github.com/jean82290/writebook-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Railway routes traffic to. Writebook listens on 8080; leave as is. |
| `ADMIN_NAME` | Admin | Display name of the administrator account created on first boot. |
| `ADMIN_EMAIL` | - | Email you will sign in with. Your administrator account is created with it on first boot. |
| `ADMIN_PASSWORD` | (secret) | Password for the administrator account. Generated at deploy time; only used on first boot. Change it from your Writebook profile afterwards. |
| `JOB_CONCURRENCY` | 1 | Number of background job workers. 1 is plenty for most sites and keeps usage low. |
| `SECRET_KEY_BASE` | (secret) | Signs sessions and cookies. Generated at deploy time; changing it later signs everyone out. |
| `WEB_CONCURRENCY` | 1 | Number of web processes. 1 is plenty for most sites and keeps usage low. |
| `WRITEBOOK_VERSION` | 1.2.4 | Tag of the official image ghcr.io/basecamp/writebook to build from. Set a newer tag and redeploy to upgrade. |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/rails/storage`

**Category:** CMS · **Languages:** Shell, Dockerfile, Ruby

[View on Railway →](https://railway.com/deploy/writebook)
