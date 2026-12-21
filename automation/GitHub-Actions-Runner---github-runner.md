# Deploy GitHub Actions Runner on Railway

Self-hosted runner for CI jobs in GitHub Actions. Registers automatically.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/github-runner)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/github-runner?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=github-runner)

A [self-hosted GitHub Actions runner](https://github.com/actions/runner) runs your workflow jobs on your own machine instead of GitHub's. This template runs one on Railway for a repository or a whole organization. It registers itself and keeps its registration across redeploys. Jobs get sudo, git, Node (through `actions/setup-node`), Python and a C compiler.

This is a community template, not made or supported by GitHub.

A runner registers once with a token that expires after an hour, then has to keep that registration. On a container platform, a redeploy usually wipes it, and the runner can't register again with the expired token. This template keeps the registration on a volume, so redeploys and restarts reconnect as the same runner.

**Set it up:** set `GITHUB_URL` to the repository (`https://github.com/OWNER/REPO`) or organization (`https://github.com/ORG`). Then give it one of these:

- `GITHUB_PAT`, a personal access token that can manage runners. A fine-grained token needs repository **Administration: read and write**, or for an organization, **Self-hosted runners: read and write**. A classic token needs `repo` (or `admin:org` for an organization). With it, the runner registers itself whenever it needs to, for example after you remove it on GitHub.
- `RUNNER_TOKEN`, the registration token GitHub shows under **Settings > Actions > Runners > New self-hosted runner**. It works once, within an hour; the volume keeps the runner registered after that.

**Use it:** in a workflow, set `runs-on: [self-hosted, railway]`. Change the label with `RUNNER_LABELS`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GitHub Actions Runner | `ghcr.io/two-workspaces/github-runner:fc9e341` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `GITHUB_PAT` | - | Token that can manage runners (repo Administration or org Self-hosted runners, read and write). Lets the runner register itself |
| `GITHUB_URL` | - | Repository (https://github.com/OWNER/REPO) or organization (https://github.com/ORG) the runner serves |
| `RUNNER_NAME` | - | Runner name on GitHub. Empty uses railway- plus the service ID |
| `RUNNER_GROUP` | - | Runner group, for organization runners |
| `RUNNER_TOKEN` | (secret) | Or a registration token from Settings > Actions > Runners > New self-hosted runner (expires in an hour) |
| `RUNNER_LABELS` | railway | Labels for runs-on, comma-separated (self-hosted, Linux and X64 are added by GitHub) |

## Configuration

- **Volume:** `/runner-state`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/github-runner)
