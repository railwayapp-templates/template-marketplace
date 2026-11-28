# Deploy opencode 1.19 on Railway

Open-source AI coding agent in your browser, password-protected, persistent

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opencode-119)

## About

opencode is the open-source AI coding agent. It reads your code, plans changes, edits files, runs commands and uses git, with Claude, GPT, Gemini, OpenRouter, local models or opencode's free models. Its web mode gives you the full agent in a browser, so you can work on your repositories from any device.

`opencode web` is a single process that serves the web UI and the API, and runs the agent's tools on the machine it runs on. A hosted instance needs a password on every route, a persistent workspace for repositories, persistent state for sessions and provider logins, development tools such as git, and a pinned version.

This template runs the official image at the stable 1.19.6 release. Its built-in login is protected by a generated password, the workspace and state are on a volume, and git, bash, SSH and curl are installed on start.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| opencode | `ghcr.io/anomalyco/opencode:1.19.6` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOME` | /data/home | Home directory on the volume: opencode config, provider logins and sessions |
| `PORT` | 4096 | Port of the web UI and API |
| `GH_TOKEN` | (secret) | Optional: GitHub token to clone and push private repositories over HTTPS |
| `GIT_USER_NAME` | opencode | Name for commits made in the workspace |
| `GEMINI_API_KEY` | (secret) | Optional: Google Gemini API key |
| `GIT_USER_EMAIL` | opencode@users.noreply.github.com | Email for commits made in the workspace |
| `OPENAI_API_KEY` | (secret) | Optional: OpenAI API key |
| `ANTHROPIC_API_KEY` | (secret) | Optional: Anthropic API key (Claude models) |
| `OPENCODE_PACKAGES` | git bash openssh-client curl | Alpine packages installed on every start. Add e.g. nodejs npm python3 for your projects |
| `OPENCODE_START_SH` | mkdir -p "$HOME" "$OPENCODE_WORKSPACE"
if [ -n "$OPENCODE_PACKAGES" ]; then
  apk add --no-cache $OPENCODE_PACKAGES >/tmp/apk.log 2>&1 && echo "start: installed $OPENCODE_PACKAGES" \
    || { echo "start: apk add failed, continuing without extra packages"; tail -5 /tmp/apk.log; }
fi
if command -v git >/dev/null 2>&1; then
  git config --global --get user.name >/dev/null || git config --global user.name "$GIT_USER_NAME"
  git config --global --get user.email >/dev/null || git config --global user.email "$GIT_USER_EMAIL"
  git config --global init.defaultBranch main
  git config --global --replace-all safe.directory '*'
  if [ -n "$GH_TOKEN" ]; then
    git config --global credential.https://github.com.helper '!f() { echo username=x-access-token; echo "password=$GH_TOKEN"; }; f'
  fi
fi
cd "$OPENCODE_WORKSPACE"
exec opencode web --hostname :: --port "$PORT"
 | Start script: installs packages, sets git defaults, starts the web UI (do not change) |
| `OPENCODE_WORKSPACE` | /data/workspace | Working directory on the volume where your projects live |
| `OPENROUTER_API_KEY` | (secret) | Optional: OpenRouter API key (many models with one key) |
| `OPENCODE_SERVER_PASSWORD` | (secret) | Password for the login prompt (generated). Read it here after deploy |
| `OPENCODE_SERVER_USERNAME` | (secret) | Username for the login prompt |
| `OPENCODE_DISABLE_AUTOUPDATE` | true | Keep the pinned version; upgrade by changing the image tag |

## Configuration

- **Start command:** `/bin/sh -c 'printenv OPENCODE_START_SH > /tmp/start.sh && exec /bin/sh /tmp/start.sh'`
- **Healthcheck:** `/site.webmanifest`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/opencode-119)
