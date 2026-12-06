# Deploy GitHub Actions Self-Hosted Runner (Ubuntu 24.04) on Railway

Self-hosted GitHub Actions runner that re-registers itself. No Docker.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/github-actions-self-hosted-runner-2338-u)

## About

A GitHub Actions self-hosted runner on Railway: it registers with your repository or organization, picks up jobs whose `runs-on` asks for it, and keeps its registration on a volume so restarts and redeploys need no new token. Ubuntu 24.04 with git, compilers, Python, jq and the GitHub CLI. Docker is not available.

A self-hosted runner is GitHub's open-source `actions/runner` program. It opens an outbound HTTPS connection to GitHub and runs the jobs GitHub assigns to it, so it needs no public port. This community template builds runner 2.338.2 from the release tarball (SHA-256 checked) on a pinned Ubuntu 24.04 image. A start script registers the runner with a registration token or a personal access token, stores the registration on a Railway volume, restarts the runner when it stops, registers again when GitHub has deleted it (with a PAT), and stays up with a clear log message instead of crash-looping when the URL or token is missing or wrong. A small private `/healthz` endpoint (no public domain) answers Railway's healthcheck with the runner's state.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GitHub Runner | [baranberkay96/github-runner-railway](https://github.com/baranberkay96/github-runner-railway) (branch: main) (root: /services/runner) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone for jobs, e.g. Europe/Istanbul. |
| `PORT` | 8080 | Port of the internal /healthz endpoint for Railway's healthcheck. Jobs do not see it. |
| `GITHUB_URL` | https://github.com/{owner}/{repo} | Required: replace with your repository URL (https://github.com/{owner}/{repo}) or organization URL (https://github.com/{org}). |
| `RUNNER_NAME` | - | Optional runner name (letters, digits, . _ -). Empty: a generated railway-xxxxxx name, kept on the volume. |
| `RUNNER_SUDO` | true | Jobs may use passwordless sudo (apt-get etc.), as on GitHub-hosted runners. false removes sudo. |
| `APT_PACKAGES` | - | Optional Ubuntu packages (space-separated) installed at every start, e.g. 'postgresql-client libpq-dev'. |
| `RUNNER_GROUP` | - | Optional runner group for organization runners. Empty: the Default group. |
| `RUNNER_TOKEN` | (secret) | Required: a registration token (repo Settings > Actions > Runners > New runner; valid 1 h) or a PAT that may manage self-hosted runners. |
| `RUNNER_LABELS` | railway | Extra labels, comma-separated, for runs-on. self-hosted, Linux and X64 are always added. |
| `RUNNER_EPHEMERAL` | false | true: a fresh registration for every job (needs a PAT). false: one registration kept on the volume. |
| `RUNNER_DISABLE_UPDATE` | false | true: the runner never updates itself. GitHub stops sending jobs to outdated runners after a while. |

## Configuration

- **Healthcheck:** `/healthz`
- **Volume:** `/data`

**Category:** Other · **Tags:** github, github-actions, ci, cd, runner · **Languages:** Shell, Dockerfile, Python

[View on Railway →](https://railway.com/deploy/github-actions-self-hosted-runner-2338-u)
