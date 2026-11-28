# Deploy Flask on Railway

Deploy a minimal Python Flask web app with Gunicorn and HTTPS in one click.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/flask-python-starter)

## About

![Flask logo](https://raw.githubusercontent.com/pallets/flask/main/docs/_static/flask-name.svg)

Flask is the lightweight Python web framework with **74,000+ GitHub stars**, loved for starting small and growing into APIs and full apps. This template deploys a minimal Flask app served by Gunicorn, with HTTPS, on Railway in about a minute. Heroku's always-on dyno is $7/month — a small Flask app on Railway usually runs for a few dollars a month, and the code is yours to extend.

---

`flask run` is a development server; production Flask needs a WSGI server like Gunicorn, a port the platform can route to, HTTPS and automatic redeploys. On a VPS that's a virtualenv, systemd unit, Nginx and Certbot.

On Railway, Gunicorn starts from the `Procfile`, binds to the port Railway provides, and every push to your fork redeploys automatically. Logs stream to the dashboard.

**It's a starter.** You get one route and one template to build from — no database, auth or background workers. The container filesystem resets on each deploy, so keep data in a database or a volume.

Typical cost: **~$1–5/month** in Railway usage for a small app, within the $5 Hobby plan. Heroku charges $5 for an Eco dyno that sleeps and $7 for one that stays up; Render's free tier spins down after 15 minutes idle.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Server | [alphasecio/flask](https://github.com/alphasecio/flask) | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** HTML, CSS, Python, Procfile

[View on Railway →](https://railway.com/deploy/flask-python-starter)
