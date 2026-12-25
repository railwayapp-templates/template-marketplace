# Deploy Reactive Resume on Railway

Resume builder with templates, PDF export and public sharing

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/reactive-resume-2)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/reactive-resume-2?utm_campaign=reactive-resume)

![Reactive Resume features](https://raw.githubusercontent.com/INAPP-Mobile/reactive-resume/main/assets/features.jpg)

Reactive Resume is a free and open-source resume builder (MIT, 46k+ GitHub stars) — write once, pick a template, adjust colours, fonts and section order with a live preview, then export to PDF or publish at a shareable link. One click deploys the official two-service self-host shape (app + PostgreSQL) with every secret generated and nothing to type on the deploy form.

This template wraps the official upstream images, pinned by digest: `amruthpillai/reactive-resume` v6.1.3 and PostgreSQL 16, wired over Railway private networking. Redis, object storage and an SMTP relay are optional upstream on a single server, so they are omitted — uploads use local storage on a volume, and email/password sign-up works without SMTP.

What gets deployed:

- **reactive-resume** — builder, API and PDF renderer in one Node process; volume at `/app/data` for uploads, public domain, healthcheck `GET /api/health`
- **postgres** — accounts, resumes, cover letters and applications, with its own volume; private networking only, no public domain
- **Zero-field deploy form** — `AUTH_SECRET`, `ENCRYPTION_SECRET` and the database password are generated per deploy

After deploying, open the public URL, choose **Get Started**, and register with a name, username, email and password. Create a resume, fill in the basics, and use **Sharing** to publish it at a public link. Register first, then set `FLAG_DISABLE_SIGNUPS=true` if the instance is only for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | [INAPP-Mobile/reactive-resume](https://github.com/INAPP-Mobile/reactive-resume) (root: postgres) | Database |
| reactive-resume | [INAPP-Mobile/reactive-resume](https://github.com/INAPP-Mobile/reactive-resume) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `AUTH_SECRET` | reactive-resume | (secret) |
| `PG_PASSWORD` | reactive-resume | (secret) |
| `ENCRYPTION_SECRET` | reactive-resume | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Starters · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/reactive-resume-2)
