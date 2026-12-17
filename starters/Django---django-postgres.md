# Deploy Django on Railway

Deploy a Django web app with PostgreSQL, Gunicorn and HTTPS in one click.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/django-postgres)

## About

![Django logo](https://static.djangoproject.com/img/logos/django-logo-positive.png)

Django is the batteries-included Python web framework, with **91,000+ GitHub stars**: ORM, admin panel, authentication and migrations out of the box. This template deploys a Django app with a PostgreSQL database, Gunicorn and HTTPS on Railway in a few minutes. Heroku's always-on dyno plus database starts at $12/month — a small Django app on Railway typically runs for $3–8/month.

---

Running Django in production means Gunicorn instead of `runserver`, a real database, migrations on every release, static files served efficiently, and secrets kept out of the code. Setting that up on a VPS is Nginx, systemd and a Postgres install to maintain.

On Railway, the start command runs `python manage.py migrate`, collects static files and launches Gunicorn, and WhiteNoise serves the static assets — no separate web server. Database credentials are injected automatically, and every push to your fork redeploys.

**Harden it before launch.** This starter keeps `SECRET_KEY`, `DEBUG = True` and `ALLOWED_HOSTS = ["*"]` in `mysite/settings.py`. Before real users arrive, read `SECRET_KEY` from an environment variable, set `DEBUG` to `False` and list your domain in `ALLOWED_HOSTS` and `CSRF_TRUSTED_ORIGINS`. The starter pins Django 5.0; upgrade to a supported release such as 5.2 LTS.

Typical cost: **~$3–8/month** on Railway for the app and database. Heroku's Basic dyno is $7 plus $5 for Essential-0 Postgres, and Render's free Postgres expires after 30 days.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Server | [railwayapp-templates/django](https://github.com/railwayapp-templates/django) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:latest` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Server | 8000 | Port Gunicorn listens on. Railway routes the public domain here. |
| `DISABLE_COLLECTSTATIC` | Server | 1 | Skip the builder's collectstatic step; the start command runs it. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Start command:** `gunicorn mysite.wsgi`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Tags:** python, webserver · **Languages:** Python

[View on Railway →](https://railway.com/deploy/django-postgres)
