# Deploy GitLab on Railway

GitLab CE: Git hosting and CI/CD, root password set at deploy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gitlab-2)

## About

[GitLab](https://gitlab.com/gitlab-org/gitlab) Community Edition (MIT) is a complete DevOps platform in one app: Git repositories, merge requests, issues, wikis and CI/CD pipelines. This template runs the official GitLab CE Omnibus image (19.6.1) on Railway with the root password set at deploy, sign-up off and Git over SSH working.

GitLab's Omnibus image bundles everything (Rails, Sidekiq, Gitaly, Postgres, Redis, nginx) in one container, and expects three directories to persist. A Railway service gets one volume, so this template mounts it at `/var/opt/gitlab` (repositories, the database, uploads) and moves `/etc/gitlab` onto it too. That matters more than it looks: `/etc/gitlab/gitlab-secrets.json` holds the keys that encrypt CI/CD variables, 2FA secrets and runner tokens, and a GitLab that generates a fresh one on every restart can no longer read any of them.

The root password comes from `GITLAB_ROOT_PASSWORD`, generated per deploy, so there's no first-visitor password form. New GitLab instances allow anyone to request an account; the start step turns sign-up off as soon as GitLab answers, and you add people under Admin, Users. Git over SSH goes through a Railway TCP proxy, and GitLab is told that host and port, so the clone URLs it shows are correct. Railway terminates HTTPS in front, and nginx inside GitLab listens on plain HTTP.

Before publishing I tested it on Railway. The sign-in page answered, the API returned 401 without credentials, and `/users/sign_up` redirected to sign-in because sign-up was off. Root signed in with the generated password and had admin rights. I created a project with a README, committed a file through the API and stored a masked CI/CD variable. The SSH port answered with an OpenSSH banner through the TCP proxy. After two restarts, root signed in again, the commit was there, and the CI/CD variable still decrypted to the same value, which only works when `gitlab-secrets.json` survived.

GitLab is heavy: it used about 3.4 GB of RAM (3.8 GB at peak during the first start), roughly $35 a month on Railway's usage pricing before CI jobs, so it needs a Hobby plan or higher. The first start takes about four minutes while GitLab configures itself. To fit one Railway service, the template turns off the parts that need more: the container registry, GitLab Pages, the Kubernetes agent server and the built-in Prometheus. Railway's Hobby volumes stop at 5 GB, which holds a team's code but not large binaries; Pro volumes go to 1 TB.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GitLab | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /gitlab) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port Railway routes HTTPS traffic to |
| `GITLAB_URL` | - | Open this and sign in as root with GITLAB_ROOT_PASSWORD |
| `GITLAB_ROOT_EMAIL` | - | Your email, for the root account |
| `GITLAB_EXTRA_CONFIG` | - | Optional: extra gitlab.rb lines, e.g. SMTP settings (Railway blocks outbound SMTP below the Pro plan) |
| `GITLAB_ROOT_PASSWORD` | (secret) | Password of the root (admin) account, set on the first start (generated) |

## Configuration

- **Healthcheck:** `/users/sign_in`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22
- **Volume:** `/var/opt/gitlab`

**Category:** Other · **Tags:** gitlab, git, ci-cd, devops, github-alternative, code-hosting · **Languages:** Shell, Dockerfile, JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/gitlab-2)
