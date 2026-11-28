# Deploy PHP 8.6 Starter on Railway

PHP 8.6.0 on the official image, with nginx and php-fpm

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/php-86-starter)

## About

PHP 8.6 Starter is a minimal, production-ready starting point for running PHP 8.6.0 on Railway. It uses PHP 8.6.0 on the official image, serves it with nginx and php-fpm, and includes /api/health and /api/info endpoints so you can verify the runtime and its PHP 8.6 features right after deploying.

Live verified on Railway on 2026-11-20: a fresh deploy went from build start to a passing healthcheck in about 1 minute 48 seconds, with /api/health and /api/info verified against the running service.

Deploying this template builds a Docker image based on the official PHP 8.6.0 image, configures nginx to proxy PHP requests to php-fpm, and exposes the app on Railway with public networking and a healthcheck on /api/health. No environment variables are required to run it; an optional DATABASE_URL can be set later if your app needs a database. Railway handles the build, deployment, and domain, so you can focus on writing PHP.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| php-86-starter-railway | [AdeelAhmedKhan/php-86-starter-railway](https://github.com/AdeelAhmedKhan/php-86-starter-railway) | Web service |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** Dockerfile, PHP, Shell

[View on Railway →](https://railway.com/deploy/php-86-starter)
