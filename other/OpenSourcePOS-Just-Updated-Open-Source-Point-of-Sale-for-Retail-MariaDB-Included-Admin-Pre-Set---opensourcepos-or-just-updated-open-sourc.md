# Deploy OpenSourcePOS | (Just Updated) Open Source Point of Sale for Retail, MariaDB Included, Admin Pre-Set on Railway

OpenSourcePOS point of sale software: retail POS, inventory, self-hosted

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opensourcepos-or-just-updated-open-sourc)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields. OpenSourcePOS, the open-source web point of sale for retail (sales register, inventory, customers, suppliers, receipts, reports), comes up with a MariaDB database, an administrator account already created from a generated password, and a public HTTPS address. The contract below lists every address, variable name and one script that logs in and creates a customer.

OpenSourcePOS here is the official `jekkos/opensourcepos` image, version 3.4.3 (CodeIgniter 4, PHP 8.2, Apache), behind a thin wrapper pinned by digest.

This template runs two services: OpenSourcePOS (wrapper image) and MariaDB 11.8. On every boot the wrapper binds Apache to Railway's port, waits for MariaDB, runs the database migrations, generates the application encryption keys once and stores them on the volume, and replaces the factory login `admin` / `pointofsale` with the password in `ADMIN_PASSWORD` while the account still has the factory password. Redeploys keep the keys, the sessions and the data.

Two details matter on Railway. The edge address rotates between requests, so the wrapper turns off the application's IP-bound sessions; without that, every login is thrown back to the login page. And the shop's uploads live on the `/data` volume.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` value of the `opensourcepos` service (the web application at `/`)
- Private URL: `http://opensourcepos.railway.internal:8080`
- Credentials: `ADMIN_PASSWORD` (password of the user `admin`, generated, 32 characters); `MYSQL_PASSWORD` and `MYSQL_HOST_NAME` are internal and need not be handled
- Auth: session cookie. `POST /login` with form fields `username=admin` and `password` answers 303 and sets the `ospos_session` cookie; writes also send the CSRF token (form field `csrf_ospos_v4`, the 32 hex characters printed in the page script of `/customers`)
- Health: `GET /login` returns 200 without authentication; with the header `X-Requested-With: XMLHttpRequest`, `POST /customers/save/-1` without a session returns 401 (write without key: 401)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mariadb | `ghcr.io/bon5co/opensourcepos-railway-mariadb:11.8.2@sha256:f261b86c34cac16af4e1e5380c7d2ef8c9af26c3b9eb5600bf7c17bc185a2581` | Database |
| opensourcepos | `ghcr.io/bon5co/opensourcepos-railway:3.4.3@sha256:a5752843119ca03454ecf9ab340320b6c90e3496df7d56e41428c06202f93ca4` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MARIADB_PASSWORD` | mariadb | (secret) |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |
| `ADMIN_PASSWORD` | opensourcepos | (secret) |
| `MYSQL_PASSWORD` | opensourcepos | (secret) |

## Configuration

- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/opensourcepos-or-just-updated-open-sourc)
