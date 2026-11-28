# Deploy xyOps on Railway

Job scheduler with visual workflows, server monitoring and alerting

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/xyops-1)

## About

[xyOps](https://github.com/pixlcore/xyops) is a self-hosted platform for job scheduling, visual workflow automation, server monitoring, alerting and incident response. It is the next generation of Cronicle.

This template runs the official `ghcr.io/pixlcore/xyops:latest` image as a single conductor with a built-in local worker, and keeps its data on a persistent volume at `/opt/xyops/data`. The default `admin` / `admin` login is replaced on first start: the username is `admin` and the password is the generated `ADMIN_PASSWORD` variable of the service. Open the service Variables tab, copy it, then sign in at the public URL. Jobs run commands on the service itself, so keep the password private. To monitor other servers, add them from the Servers page.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| xyOps | `ghcr.io/pixlcore/xyops:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `XY_SECRET_KEY` | (secret) |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'cd /opt/xyops; if [ ! -f conf/config.json ]; then mkdir -p conf; cp -a sample_conf/. conf/; printf "{\"secret_key\":\"%s\"}\n" "$XY_SECRET_KEY" > conf/overrides.json; fi; (until curl -fs http://127.0.0.1:5522/api/app/ping >/dev/null 2>&1; do sleep 2; done; if [ ! -f data/.admin_pw_set ]; then node bin/storage-cli.js admin admin "$ADMIN_PASSWORD" --force && touch data/.admin_pw_set; fi) & exec bash bin/container-start.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/xyops/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/xyops-1)
