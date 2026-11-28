# Deploy Semaphore UI on Railway

Web UI for Ansible, Terraform and OpenTofu with schedules and access

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/semaphore-ui-1)

## About

[Semaphore UI](https://github.com/semaphoreui/semaphore) is a web interface for running Ansible playbooks, Terraform/OpenTofu code and shell scripts. It adds projects, inventories, key storage, schedules, notifications and access control on top of those tools.

This template runs the official `semaphoreui/semaphore` image with the built-in SQLite database and a persistent volume at `/var/lib/semaphore`, which holds the database and the generated config, so everything survives redeploys. No separate database service is needed.

The admin user is `admin`. Its password is generated for you at deploy time: open the service's Variables tab in Railway and copy `SEMAPHORE_ADMIN_PASSWORD`, then sign in on first visit. Semaphore can run commands and store SSH keys, so keep that password private and change it under your user settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Semaphore UI | `semaphoreui/semaphore:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SEMAPHORE_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'export SEMAPHORE_DB_DIALECT=sqlite SEMAPHORE_ADMIN=admin SEMAPHORE_CONFIG_PATH=/var/lib/semaphore/config; exec /usr/local/bin/server-wrapper'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/semaphore`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/semaphore-ui-1)
