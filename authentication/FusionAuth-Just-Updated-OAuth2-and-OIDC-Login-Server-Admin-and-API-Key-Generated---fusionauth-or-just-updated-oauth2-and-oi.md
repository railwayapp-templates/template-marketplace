# Deploy FusionAuth | (Just Updated) OAuth2 and OIDC Login Server, Admin and API Key Generated on Railway

FusionAuth: OAuth2, OIDC and SAML login server with REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fusionauth-or-just-updated-oauth2-and-oi)

## About

**Built for an LLM agent to deploy and use.** There is no setup wizard and nothing to fill in: an admin user and a full-access API key are created at first boot from generated secrets, and the contract below lists every address, variable name and the one script that proves it works.

FusionAuth is a customer identity and access management server. It handles registration, login, OAuth2 and OpenID Connect, SAML, multi-factor authentication, social login and user management for your applications, and exposes all of it through a REST API and an admin UI.

This template runs two services. `fusionauth` is the official `fusionauth/fusionauth-app` 1.70.0 image, pinned by digest, started in production runtime mode with silent mode on. `postgres` is PostgreSQL 17 on an attached volume, so users, applications and keys survive redeploys. FusionAuth creates its own schema and database user on first boot using the generated Postgres password, and uses its database as the search engine, so no Elasticsearch service is needed.

On the first boot against an empty database, a kickstart file registers the admin user `admin@example.com` with the generated `FUSIONAUTH_ADMIN_PASSWORD` and creates an API key from `FUSIONAUTH_API_KEY`. The setup wizard is skipped. Later redeploys find the data and do not run the kickstart again, so credentials stay the same. Change the admin email and password inside FusionAuth after you sign in if you want a human owner.

### Agent contract

- Public URL: `FUSIONAUTH_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). The admin UI is at `/admin`.
- Private URL: `http://fusionauth.railway.internal:8080`, exposed as `FUSIONAUTH_PRIVATE_URL`.
- Credentials: admin login `admin@example.com` with the password in `FUSIONAUTH_ADMIN_PASSWORD`; REST API key in `FUSIONAUTH_API_KEY`.
- Auth: send the API key in the `Authorization` header (the key itself, no `Bearer` prefix). Requests without it get `401`; a wrong password on `/api/login` gets `404`.
- Health: `GET /api/status` returns 200 without credentials (the first boot creates the schema, so allow about two minutes).
- API: REST under `/api` (users, applications, registrations, tenants, keys), OAuth2 and OIDC under `/oauth2`, discovery at `/.well-known/openid-configuration`.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| fusionauth | `fusionauth/fusionauth-app:1.70.0@sha256:c5de9a5df542f14397eaf0b857a959a2d8beb0d26044480c896726893679566f` | Web service |
| postgres | `postgres:17@sha256:3b0cda93be7c8dba2ed484d19393d93845dc3dafb88973e248ba8e6d99d784e1` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `DATABASE_PASSWORD` | fusionauth | (secret) |
| `FUSIONAUTH_API_KEY` | fusionauth | (secret) |
| `DATABASE_ROOT_PASSWORD` | fusionauth | (secret) |
| `FUSIONAUTH_ADMIN_PASSWORD` | fusionauth | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'KS=/usr/local/fusionauth/config/kickstart.json; echo eyJ2YXJpYWJsZXMiOnsiYWRtaW5FbWFpbCI6IiN7RU5WLkZVU0lPTkFVVEhfQURNSU5fRU1BSUx9IiwiYWRtaW5QYXNzd29yZCI6IiN7RU5WLkZVU0lPTkFVVEhfQURNSU5fUEFTU1dPUkR9In0sImFwaUtleXMiOlt7ImtleSI6IiN7RU5WLkZVU0lPTkFVVEhfQVBJX0tFWX0iLCJkZXNjcmlwdGlvbiI6IlJhaWx3YXkgdGVtcGxhdGUgQVBJIGtleSAoZnVsbCBhY2Nlc3MpIn1dLCJyZXF1ZXN0cyI6W3sibWV0aG9kIjoiUE9TVCIsInVybCI6Ii9hcGkvdXNlci9yZWdpc3RyYXRpb24iLCJib2R5Ijp7InVzZXIiOnsiZW1haWwiOiIje2FkbWluRW1haWx9IiwicGFzc3dvcmQiOiIje2FkbWluUGFzc3dvcmR9IiwiZGF0YSI6eyJjcmVhdGVkQnkiOiJyYWlsd2F5LXRlbXBsYXRlLWtpY2tzdGFydCJ9fSwicmVnaXN0cmF0aW9uIjp7ImFwcGxpY2F0aW9uSWQiOiIje0ZVU0lPTkFVVEhfQVBQTElDQVRJT05fSUR9Iiwicm9sZXMiOlsiYWRtaW4iXX19fV19 | base64 -d > $KS; export FUSIONAUTH_APP_KICKSTART_FILE=$KS FUSIONAUTH_APP_HTTP_PORT=${PORT:-9011} FUSIONAUTH_APP_RUNTIME_MODE=production FUSIONAUTH_APP_SILENT_MODE=true SEARCH_TYPE=database FUSIONAUTH_USE_GLOBAL_JAVA=1 FUSIONAUTH_APP_MEMORY=768M DATABASE_ROOT_USERNAME=postgres DATABASE_USERNAME=fusionauth FUSIONAUTH_ADMIN_EMAIL=admin@example.com JAVA_TOOL_OPTIONS=-XX:ActiveProcessorCount=2; exec /usr/local/fusionauth/fusionauth-app/bin/start.sh'`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/fusionauth-or-just-updated-oauth2-and-oi)
