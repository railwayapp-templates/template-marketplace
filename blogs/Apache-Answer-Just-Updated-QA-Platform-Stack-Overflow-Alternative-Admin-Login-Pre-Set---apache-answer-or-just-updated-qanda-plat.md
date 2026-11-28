# Deploy Apache Answer | (Just Updated) Q&A Platform, Stack Overflow Alternative, Admin Login Pre-Set on Railway

Apache Answer Q&A platform with REST API, admin login set at deploy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/apache-answer-or-just-updated-qanda-plat)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields. Apache Answer, the open-source Q&A platform from the Apache Software Foundation (questions, answers, votes, tags, search, a REST API and a Swagger UI), starts with its admin account already created and a generated password, so nobody has to win a race to the setup wizard.

This is the official `apache/answer` image, version 2.0.3, pinned by digest. People use Answer as a Stack Overflow alternative: a support forum, an internal knowledge base, a developer community or a place for an agent team to record and look up decisions.

This template runs one service from a wrapper image. Upstream's installer is a browser wizard that whoever visits first completes, and so owns the site. The wrapper runs Answer's own environment-variable install instead: on first boot it creates the SQLite database, the config file and the admin user from `ADMIN_PASSWORD` and `SITE_URL`. A volume at `/data` holds config, database, uploads and cache, so redeploys keep every question and user. The listen address follows Railway's injected `PORT` on every boot.

The admin password is set once, on first boot. Changing `ADMIN_PASSWORD` afterwards does not change the stored password; change it in the web UI. The public address in `SITE_URL` is stored in the database at install; if you add a custom domain, change the site URL under Admin > General. The admin email is `admin@example.com` until you change it in the profile settings.

### Agent contract

- Public URL: `SITE_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`)
- Private URL: `http://answer.railway.internal:8080`
- Credentials: `ADMIN_PASSWORD` (generated, 32 characters); the admin login is email `admin@example.com`, user name `admin`
- Auth: `POST /answer/api/v1/user/login/email` with the email and password returns an `access_token`; send it as the `Authorization` header (no `Bearer` prefix) on every write
- Health: `GET /healthz` returns 200 without authentication; reads of public questions need no credentials, writes without a token return 401

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| answer | `ghcr.io/bon5co/answer-railway:latest@sha256:3498990efc0dcf3e0ce5fa1a1a575bf6c1af0b98565750dabdc4bf9358cae454` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Blogs

[View on Railway →](https://railway.com/deploy/apache-answer-or-just-updated-qanda-plat)
