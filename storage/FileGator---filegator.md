# Deploy FileGator on Railway

Self-hosted multi-user file manager with uploads and sharing

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/filegator)

## About

FileGator is a powerful multi-user file manager for the web — upload, download, preview, edit, zip, and share files from any browser, with admins and users who each get their own home folder and permissions. One-click deploy creates a single service with a persistent volume and no database: users live in a JSON file and files in a repository folder, both on the volume. After deploy, sign in as `admin` with the generated password from your project's variables.

Hosting FileGator on Railway keeps your files on your own volume instead of a third-party cloud. The deployment is a single always-on PHP/Apache service: the wrapper maps Railway's injected `PORT` onto Apache, wires the volume under both data directories, sets the admin password from a generated variable exactly once, and replaces upstream's public-default CSRF key with a fresh random value on every boot. The only deploy-form field is the generated admin password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| filegator | [INAPP-Mobile/filegator](https://github.com/INAPP-Mobile/filegator) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/filegator)
