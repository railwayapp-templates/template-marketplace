# Deploy Jenkins | (Just Updated) CI/CD Server, Generated Admin Login and API Token on Railway

Jenkins CI/CD server with Pipeline, Git, JCasC, generated admin login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jenkins-or-just-updated-cicd-server-gene)

## About

**Built for an LLM agent to deploy and use.** There is no setup wizard and nothing to fill in: the admin password and an API token are generated at deploy time, Jenkins is configured as code on first boot, the contract below lists every URL and variable name, and one working script creates a Pipeline job and runs it over the REST API.

Jenkins is the open-source automation server for building, testing and deploying software: Pipelines as code, thousands of plugins, distributed builds. This template runs the official Jenkins LTS image (JDK 21) with a small wrapper that preinstalls the common plugins and creates the admin login, and keeps `JENKINS_HOME` on a Railway volume so jobs, credentials and build history survive redeploys.

This template runs one service, built from the official **jenkins/jenkins** `lts-jdk21` image (pinned by digest) in the public wrapper [bon5co/jenkins-railway](https://github.com/bon5co/jenkins-railway), with the volume at `/var/jenkins_home`. The setup wizard is disabled and Jenkins is configured by Configuration as Code: one `admin` user whose password is `JENKINS_ADMIN_PASSWORD`, anonymous access off, sign-up off, and the Jenkins URL taken from the Railway public domain. An init script installs `JENKINS_API_TOKEN` as a fixed API token for `admin`, so scripts can authenticate without a browser. About 80 plugins are preinstalled, including Pipeline, Git, GitHub, Credentials Binding, Timestamper and Matrix Authorization. The entrypoint runs as root only to fix ownership of the root-owned Railway volume, then drops to the `jenkins` user.

The built-in node runs 2 executors, which is enough for light builds. For heavy builds add an agent: Railway cannot expose the classic inbound agent port 50000 here (a public TCP proxy and the HTTP healthcheck are mutually exclusive on one service), so agents connect over WebSocket through the public HTTPS URL (`java -jar agent.jar -url $JENKINS_URL -webSocket ...`).

### Agent contract

- Public URL: `https://`, on the `jenkins` service (set `JENKINS_URL` to it, no trailing slash)
- Private URL: `http://jenkins.railway.internal:8080`
- Credentials: user `admin`, password in `JENKINS_ADMIN_PASSWORD`, API token in `JENKINS_API_TOKEN` (both on the `jenkins` service)
- Auth: HTTP Basic with `admin` and `JENKINS_API_TOKEN` (or the password) on every API call; anonymous requests get 403; API-token calls need no CSRF crumb
- Health: `GET /login` returns 200 with no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| jenkins | `ghcr.io/bon5co/jenkins-railway:2.580.2@sha256:2e4e0a4dda110900721aee4c927cd3b534b8ad444101ef013a3ba8f55d3d09da` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JENKINS_API_TOKEN` | (secret) |
| `JENKINS_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/jenkins_home`

**Category:** Other

[View on Railway →](https://railway.com/deploy/jenkins-or-just-updated-cicd-server-gene)
