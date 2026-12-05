# Deploy GitLab on Railway

Self-hosted Git server with CI/CD, issues and merge requests (GitLab CE)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/git-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/git-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=gitlab)

[GitLab](https://gitlab.com/gitlab-org/gitlab) is an open-source DevOps platform and the best-known self-hosted alternative to GitHub: Git repositories with merge requests and code review, issues and boards, a wiki, a package registry, and CI/CD pipelines defined in `.gitlab-ci.yml`. This template runs GitLab Community Edition 19.6 from GitLab's official Omnibus image as one Railway service with one volume: the web app, Git storage, background jobs, PostgreSQL and Redis all run inside it, the way GitLab ships them.

This is a community template, not made or supported by GitLab Inc.

Deploy and open the Railway domain. A page says "GitLab is starting" for about four minutes on the first boot and then turns into the sign-in page. Sign in as `root` with the generated `GITLAB_ROOT_PASSWORD` from the GitLab service's Variables tab, then change the password under your profile: the variable is only read on the first boot.

**Memory:** GitLab is a large application. It uses about 3.5 GB at rest with this template's settings, so the service needs a memory limit of at least 4 GB (Hobby or Pro). On Railway's Free and Trial plans it cannot run; instead of crashing, the service shows a page that says so. Budget for the memory before you deploy: this is not a small-plan app.

**Accounts:** registration is closed, so nobody can sign up on your public address. Create users under Admin > Users, or open registration under Admin > Settings > General > Sign-up restrictions. `GITLAB_SIGNUP_ENABLED=true` before the first deploy leaves it open, with new accounts waiting for your approval.

**Cloning:** over HTTPS on the Railway domain, with a personal access token as the password. Git over SSH is off: Railway's rules don't allow SSH daemons, so the template sets `GITLAB_DISABLE_OPENSSH=true` and opens no port 22. To hide the SSH address from Clone buttons, set Admin > Settings > General > Visibility and access controls > Enabled Git access protocols to *Only HTTP(S)*.

**CI/CD runners:** GitLab schedules pipelines, but jobs run on runners, and a runner with the Docker executor needs a Docker daemon that Railway services don't have. Install GitLab Runner on a machine of your own (a small VPS or your laptop) and register it under Admin > CI/CD > Runners. Everything else in CI/CD (pipelines, artifacts, variables, schedules) is served from here.

**Email:** off by default, because GitLab would otherwise queue mail it can't send. To turn it on, set `SMTP_ADDRESS`, `SMTP_PORT`, `SMTP_USER_NAME`, `SMTP_PASSWORD` and `SMTP_FROM` and redeploy. Railway allows outbound SMTP on the Pro plan only. Without email, reset a user's password under Admin > Users.

**Your data:** repositories, the database, uploads, CI artifacts and GitLab's secrets file are all on the service's volume at `/var/opt/gitlab`, and redeploys keep them. A fresh install uses about 0.6 GB; watch the volume as repositories and artifacts grow, and resize it in the volume's settings. For a copy outside Railway, run `gitlab-backup create` over `railway ssh` and download the archive from `/var/opt/gitlab/backups`, together with `/etc/gitlab/gitlab-secrets.json`: a backup can't be restored without that file.

**Custom domain:** add it under the service's Settings > Networking (port 80), set `GITLAB_EXTERNAL_URL=https://git.example.com` and redeploy. GitLab then uses it in links and clone addresses.

**More settings:** anything `gitlab.rb` accepts can be put in a `GITLAB_OMNIBUS_CONFIG` variable, one setting per line, for example `gitlab_rails['time_zone'] = 'Europe/Warsaw'`. `PUMA_WORKERS=2` gives a larger team more web capacity for about 1 GB per worker.

**Upgrades:** the template pins a GitLab release, and your deployment stays on it until you change the image under the service's Settings > Source. Images are tagged by GitLab version (`ghcr.io/two-workspaces/gitlab:19.6.2`). GitLab only upgrades along [its upgrade path](https://docs.gitlab.com/update/upgrade_paths/): move one minor version at a time and never skip a required stop. Take a backup first.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GitLab | `ghcr.io/two-workspaces/gitlab:a2851ac` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port the web side listens on; the Railway domain points here. Leave it at 80. |
| `SMTP_FROM` | - | Optional: sender address, for example gitlab@example.com. |
| `SMTP_PORT` | 587 | Optional: SMTP port (587, or 465 for implicit TLS). |
| `PUMA_WORKERS` | 0 | Extra web server processes. 0 runs one process, enough for a small team; each worker adds about 1 GB of memory. |
| `SMTP_ADDRESS` | - | Optional: SMTP server for GitLab's emails (invitations, password resets, notifications). Empty turns email off. Railway only allows outbound SMTP on the Pro plan. |
| `SMTP_PASSWORD` | (secret) | Optional: SMTP password. |
| `SMTP_USER_NAME` | - | Optional: SMTP user name. |
| `GITLAB_EXTERNAL_URL` | - | Address people reach GitLab at, used in clone URLs and links. Set it to your custom domain when you add one, then redeploy. |
| `GITLAB_ROOT_PASSWORD` | (secret) | Generated password for the root account: sign in as root with it. Used on the first boot only; change it afterwards under your profile. |
| `GITLAB_SIGNUP_ENABLED` | false | false keeps registration closed, so only accounts you create can sign in. Used on the first boot only; afterwards change it under Admin > Settings > General. |
| `GITLAB_DISABLE_OPENSSH` | true | Keeps GitLab's built-in SSH server off: Railway's rules don't allow SSH daemons. Clone over HTTPS. |

## Configuration

- **Healthcheck:** `/-/railway/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/opt/gitlab`

**Category:** Other

[View on Railway →](https://railway.com/deploy/git-server)
