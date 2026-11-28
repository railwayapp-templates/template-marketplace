# Deploy secure-energy on Railway

Monitor BOCHK appointment availability with a dashboard and email alerts.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/secure-energy)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/secure-energy?utm_medium=integration&utm_source=template&utm_campaign=generic)

Deploy a Flask dashboard that checks the Bank of China (Hong Kong) appointment
system for available dates, records each check, and sends an email notification
when a configured date becomes available.

This template runs the web dashboard and background monitor from one Railway
service. The dashboard uses HTTP Basic Authentication, displays the latest result
and history, and allows monitoring settings to be saved from the web interface.

A Railway Volume is mounted at `/app/data`. It stores `config.json` and daily logs,
so settings and history survive normal redeployments. Email can be sent through
SMTP with optional Resend API fallback.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web | [wsbjj/bochk_monitor_web](https://github.com/wsbjj/bochk_monitor_web) (branch: master) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MAIL_USER` | (secret) |
| `ADMIN_PASSWORD` | (secret) |
| `ADMIN_USERNAME` | (secret) |
| `RESEND_API_KEY` | (secret) |
| `FLASK_SECRET_KEY` | (secret) |

## Configuration

- **Start command:** `gunicorn -w 1 -b 0.0.0.0:$PORT web:app`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Automation · **Languages:** Python, HTML, Procfile

[View on Railway →](https://railway.com/deploy/secure-energy)
