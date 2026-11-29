# Deploy Jenkins on Railway

Jenkins CI/CD automation server - Git, Pipeline, seeded admin

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jenkins-3)

## About

Jenkins is the leading open-source automation server — build, test, and deploy your code with freestyle jobs and declarative Pipelines, with Git support built in. This template ships Jenkins 2.580.3 LTS (MIT) pinned by digest, with the setup wizard disabled, an admin account auto-created from a generated password, and Git + Pipeline plugins preinstalled, so the first login lands straight on a working controller.

What gets deployed:

- **jenkins** — Jenkins 2.580.3 LTS controller (Java 21), Git + Pipeline plugins preinstalled, volume `/var/jenkins_home`
- **Admin account** — username `admin`, password generated on the deploy form, created on first boot

The deploy form has one generated field — the admin password — and nothing else to fill in. Log in as `admin`, create a freestyle job or a Pipeline, and run your first build. No setup wizard, no one-time password to dig out of logs.

One service from the official image (jenkins/jenkins 2.580.3 LTS, pinned by digest, MIT). Railway's injected `PORT` is honored on every boot, and the Jenkins URL is derived from the live public domain, so links and redirects work without configuration. The healthcheck is `/login` (unauthenticated, 200 when the controller is ready). All persistent state — jobs, build history, plugins, configuration — lives on the volume at `/var/jenkins_home` and survives redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| jenkins | [INAPP-Mobile/jenkins](https://github.com/INAPP-Mobile/jenkins) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JENKINS_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/jenkins_home`

**Category:** Automation · **Languages:** Dockerfile, Groovy, Shell

[View on Railway →](https://railway.com/deploy/jenkins-3)
