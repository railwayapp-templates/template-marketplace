# Deploy Koffan on Railway

Free selfhosted groceries list for families and shared households.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/koffan)

## About

Koffan is a lightweight, self-hosted shopping-list application for families and shared households. This template deploys **Koffan 2.20.0** as one service with persistent SQLite storage and a public Railway HTTPS domain.

The template uses shared-password authentication. Railway generates `APP_PASSWORD`; read it from your service variables and use it to sign in. Keep this password private. The application stores its database at `/data/shopping.db` on the attached volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Koffan | [monotykamary/railway-template-koffan](https://github.com/monotykamary/railway-template-koffan) (branch: chore/railway-20261212-koffan-220) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port of the application. |
| `APP_ENV` | production | Application environment. |
| `DB_PATH` | /data/shopping.db | Database path for SQLite. |
| `APP_PASSWORD` | (secret) | Application password. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Go, JavaScript, HTML, Python, Dockerfile, CSS

[View on Railway →](https://railway.com/deploy/koffan)
