# Deploy OpenProject Community Project Management on Railway

Project management: tasks, Gantt, boards, wiki, time tracking, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openproject-17-community)

## About

OpenProject is open-source project management software: work packages, Gantt charts, agile boards, wikis, meetings, time and cost tracking, and team planning. This community template runs OpenProject 17.9.8 Community Edition with PostgreSQL 17 and creates the administrator with a generated password, so the well-known default login is never active.

OpenProject is a Ruby on Rails application with several processes: the Puma web server, a background job worker (good_job) for e-mails, notifications and exports, Hocuspocus for collaborative editing, memcached and an Apache proxy. This template runs the official all-in-one image, which starts all of them under supervisord in one service, and connects it to Railway Postgres instead of the image's internal database. Attachments and uploaded files are stored on a Railway volume. On the first boot the image migrates the database and seeds base data, demo projects and the administrator; this wrapper always passes a validated password, because upstream falls back to `admin`/`admin` when none is set.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenProject | [baranberkay96/openproject-railway](https://github.com/baranberkay96/openproject-railway) (branch: main) (root: /services/openproject) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17.12@sha256:647d160591a2e16d2f09c5c94f76f9ef641222a89e8175601593ea5a640f663e` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | OpenProject | 8080 | Port of OpenProject's web server (Puma). Railway's healthcheck uses it; the public domain targets Apache on 80. Keep 8080. |
| `ADMIN_EMAIL` | OpenProject | admin@example.com | E-mail of the administrator created on the first boot (change it later in OpenProject). |
| `DATABASE_URL` | OpenProject | - | Postgres on the private network (no query parameters: the image's startup check passes this URL to psql through a shell). |
| `ADMIN_PASSWORD` | OpenProject | (secret) | Password of the administrator 'admin' (10-128 characters). Used on the first boot, or with ADMIN_PASSWORD_RESET=true. |
| `SECRET_KEY_BASE` | OpenProject | (secret) | Signs sessions and encrypts tokens. Keep it unchanged after the first boot. |
| `OPENPROJECT_HTTPS` | OpenProject | true | Railway serves the domain over HTTPS; OpenProject builds https links and secure cookies. |
| `ADMIN_PASSWORD_RESET` | OpenProject | (secret) | true = set the password of 'admin' to ADMIN_PASSWORD on the next boot (recovery). Set back to false afterwards. |
| `OPENPROJECT_HOST__NAME` | OpenProject | - | Public host name used in links and e-mails. Change it when you add a custom domain. |
| `OPENPROJECT_WEB_WORKERS` | OpenProject | 2 | Puma worker processes. Each needs roughly 300-400 MB; raise with the service's memory for more users. |
| `OPENPROJECT_DEFAULT__LANGUAGE` | OpenProject | en | Language of the seeded data and default for new users (e.g. en, de, fr, es, tr). |
| `POSTGRES_DB` | Postgres | openproject | Database created on the first boot (OpenProject's database). |
| `DATABASE_URL` | Postgres | - | Private connection URL. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |

## Configuration

- **Healthcheck:** `/health_checks/default`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/openproject/assets`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Tags:** openproject, project-management, gantt, scrum, kanban · **Languages:** Shell, Ruby, Dockerfile

[View on Railway →](https://railway.com/deploy/openproject-17-community)
