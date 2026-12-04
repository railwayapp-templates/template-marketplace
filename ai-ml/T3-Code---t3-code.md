# Deploy T3 Code on Railway

T3 code hosted on railway with a simple setup

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/t3-code)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/t3-code?referralCode=UEjeDc&utm_medium=integration&utm_source=button&utm_campaign=t3-code)

[T3 Code](https://t3.codes/) is the open-source "agent harness control surface": a server that runs coding agents (Claude Code, Codex, OpenCode and more) on a machine, and web, desktop and mobile apps that drive them from anywhere. This template makes that machine a Railway service: a cloud agent box with Claude Code, Codex and OpenCode preinstalled, so your agents keep working with the laptop closed and you check in from your phone.

1. Add this template
2. Once the application is deployed, copy **T3_SETUP_PASSWORD** from the service's Variables tab
3. Open the public link from railway (click the instance, then Settings, and it's under Networking). Until a browser is paired, the link opens the **/railway-pair** page, which also explains where to find the password
4. Enter that password, then click **Pair this browser**. For your phone, scan the QR code in the T3 Code app (Settings → Environments → Add). Reload the page for a new link for each device

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| T3 Code | [tpkowastaken/railway-t3-code](https://github.com/tpkowastaken/railway-t3-code) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `GH_TOKEN` | (secret) | GitHub token so agents can clone private repos, push and open PRs. Create one at https://github.com/settings/personal-access-tokens/new with Contents and Pull requests set to Read and write, for the repos you want the agent to use. |
| `DOCKER_HOST` | - | Hostname for a remote docker instance if you need to run docker - ssh://agent@<vm-ip>:<port>. You will also need to setup docker_ssh_key |
| `DOCKER_SSH_KEY` | - | The private key for that user. Paste the whole file; base64 or a single line with literal `\n` also works |
| `OPENAI_API_KEY` | (secret) | OpenAI API key that logs Codex in on first boot (billed per use). Create one at https://platform.openai.com/api-keys. Leave empty if you'd rather sign in with your ChatGPT subscription in T3. |
| `ANTHROPIC_API_KEY` | (secret) | Anthropic API key for Claude Code (billed per use). Create one at https://console.anthropic.com/settings/keys. Leave empty if you use a Claude subscription. |
| `T3_SETUP_PASSWORD` | (secret) | Password for device pairing for /railway-pair |
| `SSH_AUTHORIZED_KEYS` | - | Your public ssh key. For several keys, put one per line |
| `CLAUDE_CODE_OAUTH_TOKEN` | (secret) | Long-lived token that uses your Claude Pro or Max subscription. On any computer with Claude Code installed, run "claude setup-token", sign in, and paste the token it prints here. Leave empty if you'd rather run "claude auth login" in the T3 terminal or use the api key. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 2222
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, JavaScript, Dockerfile, Python

[View on Railway →](https://railway.com/deploy/t3-code)
