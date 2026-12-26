# Deploy Money – Firefly III Frontend on Railway

Phone-first Firefly III frontend with quick add and Apple Pay logging

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/money-firefly-iii-frontend)

## About

Money is a fast, phone-first frontend for Firefly III, made by [Muffy0906](https://github.com/Muffy0906/firefly-money). You can add a transaction in one line, log Apple Pay taps automatically from your iPhone, and see what's safe to spend until payday. It runs alongside your existing Firefly III, and your data stays in Firefly.

This template deploys Money's official Docker image, `ghcr.io/muffy0906/firefly-money`, as a single small container, with a public domain and a `/data` volume for its settings. There's no database. A small Node gateway handles sign-in and passes requests through to your Firefly III API, so your Firefly token never reaches the browser. You give it three things: your Firefly III URL, a Firefly personal access token, and a password for Money's sign-in screen. Once it's deployed, open the Railway domain, sign in, and install it on your phone as an app.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| firefly-money | `ghcr.io/muffy0906/firefly-money:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port of the service |
| `FIREFLY_URL` | - | Base URL of your Firefly III, with no trailing slash. In the same Railway project, use `http://${{<firefly-service>.RAILWAY_PRIVATE_DOMAIN}}:8080`. |
| `DASH_PASSWORD` | (secret) | Firefly III personal access token. |
| `FIREFLY_TOKEN` | (secret) | Password for the Money sign-in screen. Use something long. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/money-firefly-iii-frontend)
