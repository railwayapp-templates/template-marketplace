# Deploy Jenkins on Railway

Open-source automation server for CI/CD pipelines

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jenkins-1)

## About

[Jenkins](https://github.com/jenkinsci/jenkins) is the open-source automation server used to build, test and deploy software through pipelines and a large plugin ecosystem.

This template runs the official `jenkins/jenkins` image with a persistent volume at `/var/jenkins_home`, so jobs, plugins and settings survive redeploys. On first visit Jenkins asks for the initial administrator password: open the service's Deploy Logs in Railway and copy the password printed between the rows of asterisks, paste it into the Unlock screen, install the suggested plugins and create your admin user.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Jenkins | `jenkins/jenkins:lts-jdk17` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/jenkins_home`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/jenkins-1)
