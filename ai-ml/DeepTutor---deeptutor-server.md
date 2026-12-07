# Deploy DeepTutor on Railway

Personal AI tutor: chat, quizzes, deep research. Sign-in on, data kept.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deeptutor-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deeptutor-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=deeptutor)

[DeepTutor](https://github.com/HKUDS/DeepTutor) is an open-source personal AI tutor from the University of Hong Kong's Data Intelligence Lab. It brings chat, quizzes, deep research, step-by-step problem solving, visual explanations, reading and mastery paths together in one learning workspace, grounded in your own documents and with a memory you can inspect. This template runs a pinned DeepTutor release as one service, with sign-in turned on from the first boot and everything it keeps on a Railway volume.

- **Nobody can claim it.** Upstream starts with sign-in off, and with sign-in on but no admin, whoever opens `/register` first becomes the admin. This template turns sign-in on before the app starts and creates the administrator from `ADMIN_USERNAME` and a generated `ADMIN_PASSWORD`, so self-registration is closed from the first second.
- **Accounts for a class or a team.** The admin adds people under **Admin > Users**. Each account gets its own workspace, notebooks and memory; ordinary users can't see the admin pages or each other's data.
- **Everything on a volume.** Accounts, provider keys, knowledge bases, notebooks, memory and settings live in `/app/data`, a Railway volume, so they stay across redeploys and upgrades. Sessions stay signed in across redeploys too.
- **Bring your own model.** Add an OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter, Ollama or other provider key in **Settings > Language models** after you sign in. The key is stored on the volume, not in a Railway variable.
- **A clear page instead of a crash loop.** If the volume is missing or `ADMIN_PASSWORD` is too short, the service shows a page that says what to fix and creates nothing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| DeepTutor | [two-workspaces/deeptutor](https://github.com/two-workspaces/deeptutor) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3782 | Port Railway routes to and health-checks. Keep 3782: the web app listens there. |
| `ADMIN_PASSWORD` | (secret) | Administrator password, set on the first boot (12+ characters). Change it in the app afterwards: editing this variable later has no effect. |
| `ADMIN_USERNAME` | (secret) | Username of the administrator created on the first boot. Editing it later has no effect. |

## Configuration

- **Healthcheck:** `/api/auth/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/deeptutor-server)
