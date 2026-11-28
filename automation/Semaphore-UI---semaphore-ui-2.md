# Deploy Semaphore UI on Railway

Semaphore UI — run Ansible, Terraform and scripts from a web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/semaphore-ui-2)

## About

Semaphore UI is a modern web UI and API for running Ansible, Terraform/OpenTofu, Shell, PowerShell, and Python automation — one place to run playbooks and scripts, keep credentials encrypted, schedule jobs, and see who ran what and when. One-click deploy creates a single Go service with a persistent volume and no companion database: projects, task templates, and run history live in SQLite on the volume, and the image already ships Ansible 13.5.0, OpenTofu, Terraform, and Terragrunt, so task templates run with no extra setup. After deploy, open the public URL and log in as `admin` with the generated password from the deploy form.

Hosting Semaphore UI on Railway keeps your automation on your own volume instead of a SaaS runner. The deployment is a single always-on Go service: the wrapper maps Railway's injected `PORT` onto Semaphore's HTTP port on every boot (upstream ignores generic `PORT`), points the config and SQLite database at the volume, seeds the admin account from the deploy form on first boot, and generates the access-key encryption key once per volume so stored credentials stay encrypted across redeploys. The deploy form has one generated field and nothing to type. Ansible, Terraform, and OpenTofu ship in the image.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| semaphore | [INAPP-Mobile/semaphore](https://github.com/INAPP-Mobile/semaphore) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SEMAPHORE_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/semaphore-ui-2)
