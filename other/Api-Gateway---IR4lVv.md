# Deploy Api Gateway on Railway

A powerfull ready-to-deploy api gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/IR4lVv)

## About

An **API Gateway** acts as a single entry point for all client requests, routing them to the appropriate internal
services. Instead of clients communicating directly with multiple microservices, they only interact with the gateway,
which handles:

* 🔀 **Request routing** → A path (`/users/**`), the service it goes to and an optional rewrite of the path; created,
  edited and deleted live.
* 🌐 **Protocols** → HTTP and HTTPS, Server-Sent Events and WebSocket.
* 📜 **Centralized logging** → Every request: when, method, path, route, status, duration, source IP and user agent;
  searchable, kept 14 days by default.
* 🔒 **Service abstraction** → Clients don't need to know the internal URLs of services. Services may stay private.
* 💾 **Backup** → Every route to a JSON file, and back, all or nothing.
* 🛠️ **Admin API** → Everything the console does, for scripts and pipelines: token or Basic auth, with a lockout of
  brute force by IP.
* 🖥️ **Admin Console** → Manage routes and search the HTTP logs, in English and Spanish.

Hosting the Api-Gateway on Railway provisions a complete setup out-of-the-box. The deployment includes:

1. A **PostgreSQL database** to persist routes and logs.
2. The **gateway**, which routes the traffic, serves the admin API and logs every request. Java 25 on Spring Boot 4
   and Spring Cloud Gateway, built as a GraalVM native image.
3. The **web console**, in Flutter Web served by nginx, to manage routes and logs visually.

This setup isolates your internal microservices from the public internet while providing a single unified API endpoint.

> 📌 The whole stack runs in around **100–150 MB RAM** (the gateway alone, ~100 MB), about 1.00–1.50 USD a month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| api-gateway.console | `ghcr.io/root-101/api-gateway-console:latest` | Web service |
| api-gateway | `ghcr.io/root-101/api-gateway:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | api-gateway.console | 80 | The port on which the service runs |
| `GATEWAY_SERVICE_URL` | api-gateway.console | - | API Gateway service URL |
| `PORT` | api-gateway | 8080 | Port in which the service will be running |
| `DB_HOST` | api-gateway | - | Host of the running DB |
| `DB_NAME` | api-gateway | - | Name of the DB |
| `DB_PORT` | api-gateway | - | Port of the running DB |
| `DB_PASSWORD` | api-gateway | (secret) | Password of the DB user |
| `DB_USERNAME` | api-gateway | (secret) | Username of the DB user |
| `ADMIN_PASSWORD` | api-gateway | (secret) | Password of the admin user |
| `ADMIN_USERNAME` | api-gateway | (secret) | Username of the admin user |
| `MAINTAIN_LOGS_FOR_DAYS` | api-gateway | 14 | Amount of days the service maintain the logs |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/_admin/health`

**Category:** Other

[View on Railway →](https://railway.com/deploy/IR4lVv)
