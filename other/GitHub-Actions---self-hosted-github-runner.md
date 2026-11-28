# Deploy GitHub Actions on Railway

Run GitHub Actions jobs on your own Railway runner, no token to renew.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-github-runner)

## About

![GitHub logo](https://github.com/github.png)

GitHub Actions runs your CI and automation workflows, and a **self-hosted runner** lets those jobs execute on compute you control instead of GitHub-hosted machines. This template runs GitHub's official runner, `ghcr.io/actions/actions-runner`, as a Railway service with a small boot script that registers it for you. You paste a personal access token once; the runner then mints a fresh just-in-time registration for every job, so there is no short-lived registration token to copy and nothing expires. The runner is MIT licensed with about 6,400 GitHub stars, and the latest release is 2.338.2. Jobs run in a clean workspace each time, your build caches and dependencies can stay close to your other Railway services, and you can add replicas to run jobs in parallel. GitHub-hosted Linux runners are billed per minute once your free quota is used, roughly $0.008 per minute for a standard runner (approximate). A runner on Railway typically costs about $5–20/month depending on how busy it is.

---

Self-hosted runners are useful when GitHub-hosted minutes get expensive, when jobs need to reach private services, or when you want a fixed machine size for predictable builds.

**No registration tokens to manage.** The runner uses your personal access token to create a just-in-time registration for each job, so redeploys and restarts never need a new token pasted in.

**Ephemeral by default.** Each job gets its own registration and a wiped workspace, which is the setup GitHub recommends for self-hosted runners.

**Repository or organization runners.** Point `GITHUB_SCOPE` at `owner/repository` for one repository, or at `owner` for every repository in an organization.

**Parallel jobs with replicas.** Every replica registers under its own name, so raising the replica count runs more jobs at once.

**Safe redeploys.** A 15-minute draining window lets a running job finish before the old deployment stops.

**Labels for targeting.** Workflows choose the runner with `runs-on` and the labels in `RUNNER_LABELS`, such as `self-hosted` or `railway`.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| runner | [gridalpha/github-actions-runner-railway](https://github.com/gridalpha/github-actions-runner-railway) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port serving the health endpoint |
| `GITHUB_PAT` | - | Token used to register the runner |
| `RUNNER_WORK` | /home/runner/_work | Working directory for jobs |
| `GITHUB_SCOPE` | - | owner/repository, or owner for an org |
| `RUNNER_LABELS` | self-hosted,linux,x64,railway | Labels runs-on matches against |
| `RUNNER_GROUP_ID` | 1 | Runner group ID, 1 is Default |
| `RUNNER_EPHEMERAL` | true | Re-register before every job |
| `RUNNER_NAME_PREFIX` | railway | Prefix for the generated runner name |

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/self-hosted-github-runner)
