# Deploy grape-AI Native DevOps on Railway

AI-native DevOps: turn any Git repo into an agent-run delivery pipeline.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grape-ai-native-devops)

## About

![](https://www.grapedev.cn/assets/grape-logo.jpg)

# Deploy Grape

Grape turns any Git repository into an AI-driven development workflow: an agent pipeline picks up a
requirement, files the issue, writes the code, reviews and tests it, then builds and deploys — while
people stay on requirement setting and review.

## Deploy and Host Grape

This template deploys the full Grape server: the web console, the agent runtime and the skill library,
plus a persistent volume for data, on a single service.

### Resource Requirements

- **RAM: 2 GB minimum** (4 GB recommended). The app's baseline sits at ~400 MB,
  and the `opencode` engine needs several hundred MB more at task start. On the
  512 MB (Hobby) tier, tasks fail with `exit_code=-9` / `killed by SIGKILL`
  (container OOM).
- Keep concurrency at **1 task** on smaller instances to avoid stacked memory
  spikes.

### About Hosting Grape

- **Persistent Storage** — `/app/data` holds the SQLite database, the JWT secret cache and the engine
  configuration, so accounts, repositories and task history survive every redeploy.
- **Ready-to-Use Defaults** — the container ships the execution engine, the skill library and the Vue
  console. `JWT_SECRET` and the admin console password are generated for you, `LLM_PROVIDER` defaults to
  `openrouter`, `COOKIE_SECURE` is on, and the public base URL is derived from the generated domain at
  first boot.
- **Browser-Only Bootstrap** — no SSH and no CLI: open the domain, sign in, point Grape at a repository,
  and the VOD → Issue → Coding → QA → SRE pipeline runs from the console.

### Common Use Cases

- Running an agent pipeline over an existing codebase: issues triaged, code written, QA verified, deploys produced.
- Evaluating AI-native delivery on a real repository before rolling it out to a team.
- A private, self-hosted alternative to SaaS delivery bots, where the repository stays the source of truth.

### Dependencies for Grape Hosting

- A model provider API key (`LLM_API_KEY`) — the only field you must fill in.
- A Git platform account for repository integration: GitHub, GitCode, Gitee or GitLab.
- Optional: your own OAuth application credentials to enable third-party sign-in.

### Why Deploy Grape

- **One service, one volume.** No external database, no message queue, no separate worker to orchestrate.
- **The pipeline is the product.** Requirements, decisions, review evidence and delivery records all land
  back in the repository instead of a chat log.
- **Model-agnostic.** Any OpenAI-compatible endpoint works; pin it through `LLM_BASE_URL` and `LLM_MODEL`
  or leave the provider preset.

### References

- Repository: https://github.com/grape-dev/grape
- Mirror: https://gitcode.com/grape-dev/grape
- Website: https://www.grapedev.cn/
- Self-hosting guide: https://github.com/grape-dev/grape/blob/main/SETUP.HUMAN.md

### Troubleshooting

- **Page stays on "Loading…" with no styling.** The image was built without the Vue bundle
  (`/static-vue/*` requests answer with HTML). The Build stage must take minutes, not seconds.
- **Container restarts in a loop while the dashboard says "Deployment successful".** Read `Deploy Logs`,
  not `Console`; a shell syntax error in the entrypoint is the usual cause.
- **`/api/health` answers `502`.** Nothing is listening on the proxied port — set the HTTP port to `3000`.
- **Third-party sign-in is greyed out.** Add your own OAuth app credentials in the admin console
  (`Config Center → Login channels`); register the callback `https:///api/auth/callback/`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| grape | [grape-dev/grape](https://github.com/grape-dev/grape) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `LLM_MODEL` | - | Optional model id on that endpoint, e.g. anthropic/claude-sonnet-4.5 (OpenRouter) or gpt-4.1-mini. Leave empty to auto-discover — every model the endpoint advertises is registered and selectable later in Agent settings. |
| `JWT_SECRET` | (secret) | JWT signing secret for user sessions and OAuth state. Pre-generated; keep it unchanged across redeploys or every existing sign-in is invalidated. |
| `LLM_API_KEY` | (secret) | API key issued by the endpoint above. Required: without it the platform boots and the UI works, but every agent task reports "no available engine". |
| `LLM_BASE_URL` | - | OpenAI-compatible base URL of your model endpoint, including /v1 — e.g. https://openrouter.ai/api/v1, https://api.openai.com/v1, https://api.deepseek.com/v1. Key and URL are a matched pair: the key must be issued by this endpoint. |
| `COOKIE_SECURE` | true | Sets the Secure flag on the refresh-token cookie. Keep true on any HTTPS host (the platform domain is HTTPS); set false only for a plain-HTTP local deployment. |
| `GRAPE_HOSTNAME` | grape | - |
| `GRAPESKILLS_REPO_URL` | https://github.com/grape-dev/grape-skills | Skills source repo URL (GitHub mirror default; US-East pulls fast, override to GitCode for CN regions) |
| `GRAPE_ADMIN_PASSWORD` | (secret) | Password for the built-in admin console account. Username is "admin"; sign in at https://YOUR-DOMAIN/admin. Use at least 8 characters and avoid common weak passwords (admin123, password, 12345678, qwerty123, the word "admin"). This value is used verbatim on first boot - there is no strength enforcement at deploy time, so pick a strong one and change it after signing in. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML · **Languages:** Python, Vue, JavaScript, HTML, Shell, CSS, PowerShell, Dockerfile, Makefile, Batchfile

[View on Railway →](https://railway.com/deploy/grape-ai-native-devops)
