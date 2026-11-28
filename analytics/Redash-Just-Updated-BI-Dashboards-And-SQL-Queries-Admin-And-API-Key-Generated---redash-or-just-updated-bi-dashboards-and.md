# Deploy Redash | (Just Updated) BI Dashboards And SQL Queries, Admin And API Key Generated on Railway

Redash SQL dashboards with worker, admin and API key generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/redash-or-just-updated-bi-dashboards-and)

## About

**Built for an LLM agent to deploy and use.** There is no manual deploy step and nothing to fill in: the admin login, the cookie and encryption secrets and a 40-character admin API key are generated at deploy time, the contract below lists every URL and variable name, and one working script connects a database, runs a query on the worker and reads the rows. An agent reads its variables, runs the curl, and has dashboards backed by SQL.

Redash is an open-source SQL dashboard and query tool: connect a database, write a query, chart it and share it. This template runs the official image as a web service plus a background worker, with PostgreSQL and Redis, an admin user and an API key already created.

This template runs four services: the official `redash/redash` image (pinned by digest) as the **web server** and again as the **worker and scheduler**, plus **PostgreSQL** (volume at `/var/lib/postgresql`) and **Redis** (volume at `/data`). At every boot the web service waits for Postgres, creates the tables once under a database lock, creates the admin user if it does not exist and sets the admin password and API key from the generated variables, so they are the same after every redeploy. Version checks are off, the datasource encryption key is shared with the worker, and gunicorn binds Railway's `$PORT`. Queries run on the worker, so a slow query never blocks the UI.

### Agent contract

- Public URL: `REDASH_HOST` (`https://`), on the `redash` service
- Private URL: `http://redash.railway.internal:8080`
- Credentials: `REDASH_ADMIN_EMAIL` and `REDASH_ADMIN_PASSWORD` (browser sign-in at `/login`), `REDASH_ADMIN_API_KEY` (admin API key), all on the `redash` service. The bundled database password is `POSTGRES_PASSWORD` on the `postgres` service.
- Auth: send the API key as `Authorization: Key `; anonymous calls are rejected
- Health: `GET /ping` returns 200 `PONG` with no auth

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:17.10-trixie` | Database |
| redash-worker | `redash/redash:26.9.0@sha256:fced015dbdb8bf171cbffe73e7841c9331c088b0fbf9542427cf4e72daa7f3c3` | Worker |
| redis | `redis:8.8.1-trixie` | Database |
| redash | `redash/redash:26.9.0@sha256:fced015dbdb8bf171cbffe73e7841c9331c088b0fbf9542427cf4e72daa7f3c3` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `REDASH_SECRET_KEY` | redash-worker | (secret) |
| `REDASH_COOKIE_SECRET` | redash-worker | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `REDASH_SECRET_KEY` | redash | (secret) |
| `REDASH_ADMIN_API_KEY` | redash | (secret) |
| `REDASH_COOKIE_SECRET` | redash | (secret) |
| `REDASH_ADMIN_PASSWORD` | redash | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'echo IyEvYmluL2Jhc2gKIyBSZWRhc2ggd29ya2VyICsgc2NoZWR1bGVyIGJvb3QgZm9yIFJhaWx3YXkuIEJvdGggcnVuIGluIHRoaXMgb25lIHNlcnZpY2U7IGlmIGVpdGhlcgojIGV4aXRzIHRoZSBjb250YWluZXIgZXhpdHMgc28gdGhlIHJlc3RhcnQgcG9saWN5IGJyaW5ncyBib3RoIGJhY2suCnNldCAtZXUKY2QgL2FwcAoKZXhwb3J0IFdPUktFUlNfQ09VTlQ9IiR7V09SS0VSU19DT1VOVDotMn0iCmV4cG9ydCBSRURBU0hfVkVSU0lPTl9DSEVDSz1mYWxzZQoKIyBUaGUgc2VydmVyIHNlcnZpY2UgY3JlYXRlcyB0aGUgdGFibGVzOyB3YWl0IGZvciBpdCByYXRoZXIgdGhhbiBjcmFzaC1sb29wLgpmb3IgaSBpbiAkKHNlcSAxIDE4MCk7IGRvCiAgaWYgcHl0aG9uIC0gPDwnUFknIDI+L2Rldi9udWxsCmltcG9ydCBvcywgcHN5Y29wZzIKYyA9IHBzeWNvcGcyLmNvbm5lY3Qob3MuZW52aXJvblsiUkVEQVNIX0RBVEFCQVNFX1VSTCJdKQpjLmN1cnNvcigpLmV4ZWN1dGUoIlNFTEVDVCAxIEZST00gb3JnYW5pemF0aW9ucyBMSU1JVCAxIikKUFkKICB0aGVuIGJyZWFrOyBmaQogIGVjaG8gIltyYWlsd2F5XSB3YWl0aW5nIGZvciByZWRhc2ggdGFibGVzICgkaSkiCiAgc2xlZXAgMwpkb25lCgplY2hvICJbcmFpbHdheV0gcmVkYXNoIHdvcmtlciB1aWQ9JChpZCAtdSkgd29ya2Vycz0kV09SS0VSU19DT1VOVCIKL2FwcC9iaW4vZG9ja2VyLWVudHJ5cG9pbnQgc2NoZWR1bGVyICYKL2FwcC9iaW4vZG9ja2VyLWVudHJ5cG9pbnQgd29ya2VyICYKd2FpdCAtbgplY2hvICJbcmFpbHdheV0gYSByZWRhc2ggYmFja2dyb3VuZCBwcm9jZXNzIGV4aXRlZDsgc3RvcHBpbmcgc28gaXQgcmVzdGFydHMiID4mMgpleGl0IDEK | base64 -d > /tmp/boot-worker.sh; exec /bin/bash /tmp/boot-worker.sh'`
- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found && chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --appendfsync everysec --dir /data'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'echo IiIiRmlyc3QtYm9vdCBzZXR1cCBmb3IgdGhlIFJlZGFzaCBzZXJ2ZXIgc2VydmljZS4KClJ1bnMgdW5kZXIgdGhlIHJlZGFzaCB1c2VyLiBIb2xkcyBhIFBvc3RncmVzIGFkdmlzb3J5IGxvY2sgc28gdGhhdCB0aGUgc2V2ZXJhbApkZXBsb3ltZW50cyBSYWlsd2F5J3MgdGVtcGxhdGUgcGlwZWxpbmUgc3RhcnRzIGF0IG9uY2UgY2Fubm90IGNyZWF0ZSB0aGUgdGFibGVzIHR3aWNlLApjcmVhdGVzIHRoZSB0YWJsZXMgd2hlbiB0aGUgZGF0YWJhc2UgaXMgZW1wdHksIGFuZCBtYWtlcyB0aGUgYWRtaW4gdXNlciBhbmQgaXRzIEFQSQprZXkgbWF0Y2ggdGhlIGRlcGxveSdzIHZhcmlhYmxlcyBvbiBldmVyeSBib290LgoiIiIKaW1wb3J0IG9zCmltcG9ydCBzdWJwcm9jZXNzCmltcG9ydCBzeXMKaW1wb3J0IHRpbWUKCmltcG9ydCBwc3ljb3BnMgoKIyBUaGUgc2NyaXB0IGlzIHdyaXR0ZW4gdG8gL3RtcCwgc28gdGhlIHJlZGFzaCBwYWNrYWdlIHVuZGVyIC9hcHAgaXMgbm90IG9uIHRoZSBwYXRoLgpzeXMucGF0aC5pbnNlcnQoMCwgIi9hcHAiKQoKTE9DS19JRCA9IDcyNzI3NAp1cmwgPSBvcy5lbnZpcm9uWyJSRURBU0hfREFUQUJBU0VfVVJMIl0KCmNvbm4gPSBOb25lCmZvciBhdHRlbXB0IGluIHJhbmdlKDkwKToKICAgIHRyeToKICAgICAgICBjb25uID0gcHN5Y29wZzIuY29ubmVjdCh1cmwpCiAgICAgICAgYnJlYWsKICAgIGV4Y2VwdCBwc3ljb3BnMi5PcGVyYXRpb25hbEVycm9yIGFzIGV4YzoKICAgICAgICBwcmludCgiW3JhaWx3YXldIHdhaXRpbmcgZm9yIHBvc3RncmVzOiIsIHN0cihleGMpLnN0cmlwKCkuc3BsaXRsaW5lcygpWzBdLCBmbHVzaD1UcnVlKQogICAgICAgIHRpbWUuc2xlZXAoMikKaWYgY29ubiBpcyBOb25lOgogICAgc3lzLmV4aXQoIltyYWlsd2F5XSBwb3N0Z3JlcyBuZXZlciBiZWNhbWUgcmVhY2hhYmxlIikKCmNvbm4uYXV0b2NvbW1pdCA9IFRydWUKY3VyID0gY29ubi5jdXJzb3IoKQpjdXIuZXhlY3V0ZSgiU0VMRUNUIHBnX2Fkdmlzb3J5X2xvY2soJXMpIiwgKExPQ0tfSUQsKSkKCnN1YnByb2Nlc3MucnVuKFsiL2FwcC9tYW5hZ2UucHkiLCAiZGF0YWJhc2UiLCAiY3JlYXRlX3RhYmxlcyJdLCBjaGVjaz1UcnVlKQoKZW1haWwgPSBvcy5lbnZpcm9uWyJSRURBU0hfQURNSU5fRU1BSUwiXS5zdHJpcCgpLmxvd2VyKCkKcGFzc3dvcmQgPSBvcy5lbnZpcm9uWyJSRURBU0hfQURNSU5fUEFTU1dPUkQiXQphcGlfa2V5ID0gb3MuZW52aXJvblsiUkVEQVNIX0FETUlOX0FQSV9LRVkiXQppZiBsZW4oYXBpX2tleSkgIT0gNDA6CiAgICBzeXMuZXhpdCgiW3JhaWx3YXldIFJFREFTSF9BRE1JTl9BUElfS0VZIG11c3QgYmUgNDAgY2hhcmFjdGVycyIpCgpjdXIuZXhlY3V0ZSgiU0VMRUNUIGNvdW50KCopIEZST00gdXNlcnMgV0hFUkUgZW1haWwgPSAlcyIsIChlbWFpbCwpKQppZiBjdXIuZmV0Y2hvbmUoKVswXSA9PSAwOgogICAgc3VicHJvY2Vzcy5ydW4oCiAgICAgICAgWyIvYXBwL21hbmFnZS5weSIsICJ1c2VycyIsICJjcmVhdGVfcm9vdCIsIGVtYWlsLCAiQWRtaW4iLCAiLS1wYXNzd29yZCIsIHBhc3N3b3JkXSwKICAgICAgICBjaGVjaz1UcnVlLAogICAgKQogICAgcHJpbnQoIltyYWlsd2F5XSBjcmVhdGVkIGFkbWluIiwgZW1haWwsIGZsdXNoPVRydWUpCgpmcm9tIHJlZGFzaC5hcHAgaW1wb3J0IGNyZWF0ZV9hcHAgICMgbm9xYTogRTQwMgoKYXBwID0gY3JlYXRlX2FwcCgpCndpdGggYXBwLmFwcF9jb250ZXh0KCk6CiAgICBmcm9tIHJlZGFzaCBpbXBvcnQgbW9kZWxzICAjIG5vcWE6IEU0MDIKCiAgICB1c2VyID0gbW9kZWxzLlVzZXIucXVlcnkuZmlsdGVyKG1vZGVscy5Vc2VyLmVtYWlsID09IGVtYWlsKS5vbmUoKQogICAgdXNlci5oYXNoX3Bhc3N3b3JkKHBhc3N3b3JkKQogICAgdXNlci5hcGlfa2V5ID0gYXBpX2tleQogICAgbW9kZWxzLmRiLnNlc3Npb24uY29tbWl0KCkKICAgIHByaW50KCJbcmFpbHdheV0gYWRtaW4gcGFzc3dvcmQgYW5kIEFQSSBrZXkgc2V0IGZvciIsIGVtYWlsLCBmbHVzaD1UcnVlKQoKY3VyLmV4ZWN1dGUoIlNFTEVDVCBwZ19hZHZpc29yeV91bmxvY2soJXMpIiwgKExPQ0tfSUQsKSkKY29ubi5jbG9zZSgpCg== | base64 -d > /tmp/redash-bootstrap.py; echo IyEvYmluL2Jhc2gKIyBSZWRhc2ggc2VydmVyIGJvb3QgZm9yIFJhaWx3YXkuIFJ1bnMgYXMgdGhlIGltYWdlJ3MgcmVkYXNoIHVzZXIgKHVpZCAxMDAwKTsgdGhlCiMgc3RhcnQgY29tbWFuZCByZXBsYWNlcyB0aGUgaW1hZ2UgRU5UUllQT0lOVCwgc28gaXQgaXMgaW52b2tlZCBoZXJlIGJ5IG5hbWUuCnNldCAtZXUKY2QgL2FwcAoKIyBTZXR0aW5ncyB0aGUgdGVtcGxhdGUgY2Fubm90IHB1Ymxpc2ggYXMgdmFyaWFibGVzIChhIGxpdGVyYWwgdmFyaWFibGUgaXMgZHJvcHBlZCBieQojIHRlbXBsYXRlR2VuZXJhdGUgYW5kIHB1Ymxpc2hlZCBhcyBhIGJsYW5rIHJlcXVpcmVkIGZpZWxkKS4KZXhwb3J0IFJFREFTSF9XRUJfV09SS0VSUz0iJHtSRURBU0hfV0VCX1dPUktFUlM6LTJ9IgpleHBvcnQgUkVEQVNIX1ZFUlNJT05fQ0hFQ0s9ZmFsc2UKZXhwb3J0IFJFREFTSF9HVU5JQ09STl9CSU5EPSJbOjpdOiR7UE9SVDotNTAwMH0iCmV4cG9ydCBSRURBU0hfR1VOSUNPUk5fVElNRU9VVD0iJHtSRURBU0hfR1VOSUNPUk5fVElNRU9VVDotMTIwfSIKCmVjaG8gIltyYWlsd2F5XSByZWRhc2ggc2VydmVyIHVpZD0kKGlkIC11KSBwb3J0PSR7UE9SVDotdW5zZXR9IHdvcmtlcnM9JFJFREFTSF9XRUJfV09SS0VSUyIKcHl0aG9uIC90bXAvcmVkYXNoLWJvb3RzdHJhcC5weQpleGVjIC9hcHAvYmluL2RvY2tlci1lbnRyeXBvaW50IHNlcnZlcgo= | base64 -d > /tmp/boot-server.sh; exec /bin/bash /tmp/boot-server.sh'`
- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/redash-or-just-updated-bi-dashboards-and)
