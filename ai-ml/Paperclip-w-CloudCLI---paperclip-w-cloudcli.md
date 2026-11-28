# Deploy Paperclip (w/ CloudCLI) on Railway

Scheduled AI agent jobs with run history, plus Claude Code in any browser.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperclip-w-cloudcli)

## About

**[User manual](https://docs-production-3003.up.railway.app)**: setup, jobs in git, updates and troubleshooting, with screenshots.

Claude on a schedule, for any recurring task, with every run on record. Connect any GitHub repo you can push to, even one unrelated to the jobs or made just for them, and tell Claude in plain words what should happen and when. Claude writes the job's instructions into that repo, schedules the job in Paperclip and tests it once. From then on Paperclip runs it on time and keeps every run. Claude Code in your browser comes with it, on your own Claude subscription.

![Paperclip (w/ CloudCLI) banner](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@9fe61a7/paperclip-cloudcli/banner.png)

Paperclip with a private Postgres, and CloudCLI with Claude Code, Codex, git and the GitHub CLI, behind one login. Your own Claude account (Pro or Max) signs in through Claude Code's official sign-in, and the token stays on your server.

### Why it's different

Most AI agents keep what you set up in their own memory, on their own server. Here, what a job does and when it runs are files in your GitHub repo. Paperclip runs them; Claude does the work.

- **Yours to keep.** A job's instructions are a skill file, its schedule an entry in `.claude/jobs.json`, both in your repo. Stop using this template and your jobs stay: plain text another scheduler or agent can run, which one command recreates on a new server.
- **Traceable.** Every change to a job, what it does or when, is a commit you can review or revert.
- **Auditable.** Every run is on record in Paperclip: status, result, full transcript, model and tokens.
- **Predictable.** Only scheduled jobs run, one task per run: the Runner does what the skill says, closes the task and stops, or marks it blocked with the reason instead of guessing. In the chat, Claude asks before anything beyond file edits and basic git and GitHub commands.
- **Easy to start.** An email and a password to deploy, a page to connect Claude and GitHub, then as many repos and jobs as you need.
- **Open.** Open-source apps on your server, and this template's code in a public repo.

### Not only for code

Git keeps the jobs; it doesn't limit what they do. A job can be anything Claude Code can do from a server: summarize a web page, check that your site answers, build a report, draft a weekly update. A job that needs a key gets it from the Runner's environment variables in Paperclip.

### Quickstart: from deploy to your first job

From a fresh deploy, with a demo repo: a coffee shop's website with three open issues.

### 1. Deploy

**1.** Press **Deploy Now**.

![Step 1: Deploy Now](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/01-deploy-now.png)

**2.** On Paperclip, press **Configure** and type your email and a password (8 to 128 characters): your login for both apps, and the whole form. Press **Save Config**.

![Step 2: email, password, Save Config](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/02-login.png)

**3.** Press **Deploy**. The first start takes a few minutes.

![Step 3: Deploy](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@e397b39/paperclip-cloudcli/manual/03-deploy.png)

**4.** Once all three are online, open the **CloudCLI** service's URL.

![Step 4: the CloudCLI service](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@1fe45bc/paperclip-cloudcli/manual/04-open-cloudcli.png)

### 2. Connect your accounts

CloudCLI opens its setup page until you finish it; redo any step later at `/setup`.

**5.** Sign in with the email and password from the deploy form.

![Step 5: setup page sign-in](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/05-setup-signin.png)

**6.** **Claude:** press **Start**: the page runs Claude Code's own `claude setup-token` and shows its link. Open it, sign in, approve, then paste the code and press **Submit**.

![Step 6: Claude sign-in link and code](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/06-claude-link.png)

**7.** **Connected**: CloudCLI and Paperclip's Runner both use it, with no redeploy.

![Step 7: Claude connected](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/07-claude-connected.png)

**8.** **GitHub:** press **Start**, enter the code at github.com/login/device and authorize. Both apps can then use your repos, private ones included.

![Step 8: GitHub code](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/08-github-code.png)

**9.** **Your repo:** choose the one for your jobs and press **Use this repo**.

![Step 9: choose the repo](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/09-repo.png)

**10.** The repo is cloned for both apps, and the **time zone** comes from your browser. Press **Finish and open CloudCLI** at the bottom.

![Step 10: repo and time zone set](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/10-repo-timezone.png)

### 3. Ask Claude for a job

**11.** CloudCLI opens a chat in your repo. **New Session** starts another.

![Step 11: a new chat in CloudCLI](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/11-cloudcli.png)

**12.** Not sure where to start? Say hi: Claude explains how jobs work and suggests some for your repo.

![Step 12: Claude suggests jobs](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/12-hi.png)

**13.** Ask for a job in plain words, with when it should run. Claude writes its instructions as a skill in your repo (here `.claude/skills/open-issues-digest/SKILL.md`), schedules the job in Paperclip and records it in `.claude/jobs.json`.

![Step 13: asking for a job](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/13-ask-job.png)

**14.** Claude runs it once as a test and reports the result, with links to Paperclip.

![Step 14: the test run result](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/14-job-tested.png)

### 4. Follow and change your jobs

Open the Paperclip service's URL, with the same login.

**15.** **Routines**: each job's schedule, next and last runs, and an on/off switch.

![Step 15: the job in Paperclip](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/15-job-page.png)

**16.** Each run is a task, where the Runner posts its result.

![Step 16: a run posts its result](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/16-digest.png)

**17.** **Agents**, **Runner**, **Runs**: every run's status, model, tokens, duration and full transcript.

![Step 17: a run with its tokens](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/17-run.png)

**18.** To change a job, ask Claude: a new time or instructions, pause, resume, run now, or show the last log.

![Step 18: changing a job by chat](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@bfae791/paperclip-cloudcli/manual/18-change-job.png)

### Good to know

- **Jobs are files in your repo.** The skill says what to do, `.claude/jobs.json` when; Paperclip runs them. Edit a skill with Claude or by hand and push: the Runner pulls before every run.
- **A new server:** connect the same repos on `/setup`, then ask Claude to restore your jobs.
- **Cost.** Each run is a Claude Code session on your subscription. The Runner uses Sonnet: the digest above took about 86,000 tokens, mostly cached. Change the model on the Runner's page.
- **More repos.** Add each on step 3 of `/setup`; a job belongs to the repo of the chat you create it in.
- **Shared memory.** A `.claude/memory/` folder in your repo becomes Claude's memory in both apps.
- **A blocked job** usually lacks a login; its task says which. Redo that step at `/setup`.
- **New password:** change `ADMIN_PASSWORD` on Paperclip, then redeploy Paperclip and CloudCLI.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Paperclip | [mikedepo/paperclip-cloudcli](https://github.com/mikedepo/paperclip-cloudcli) (branch: main) (root: /paperclip) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| CloudCLI | [mikedepo/paperclip-cloudcli](https://github.com/mikedepo/paperclip-cloudcli) (branch: main) (root: /cloudcli) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Paperclip | UTC | Advanced, leave as is: the setup page in CloudCLI takes your time zone from the browser. An IANA name here (such as America/Toronto) sets both apps' clocks and the default zone of new jobs. |
| `PORT` | Paperclip | 3100 | Paperclip's port, used by Railway's health check. |
| `ADMIN_EMAIL` | Paperclip | - | Your email. With the password below, it is your login for both Paperclip and CloudCLI. |
| `DATABASE_URL` | Paperclip | - | Connection to the private Postgres service. |
| `ADMIN_PASSWORD` | Paperclip | (secret) | Your password for both apps, 8 to 128 characters. Needed only at the first start: once setup is done, you can delete it here or seal it. To change it later, set it here again and redeploy Paperclip, then CloudCLI: every browser is signed out. |
| `BETTER_AUTH_SECRET` | Paperclip | (secret) | Signs sign-in sessions. |
| `PAPERCLIP_PUBLIC_URL` | Paperclip | - | Paperclip's public address, used for sign-in cookies and links. |
| `PAPERCLIP_DB_BACKUP_DIR` | Paperclip | /paperclip/instances/default/data/backups | Folder for the dumps, on Paperclip's volume. |
| `PAPERCLIP_DEPLOYMENT_MODE` | Paperclip | authenticated | authenticated: everyone signs in. |
| `PAPERCLIP_AGENT_JWT_SECRET` | Paperclip | (secret) | Signs the short-lived keys agents use to call Paperclip. |
| `PAPERCLIP_ALLOWED_HOSTNAMES` | Paperclip | - | Hostnames Paperclip answers besides its public URL: Railway's health check, and its private address, which CloudCLI's scheduled-jobs skill uses. |
| `PAPERCLIP_DB_BACKUP_ENABLED` | Paperclip | true | Paperclip's own database dumps (gzipped SQL) on its volume. |
| `PAPERCLIP_SECRETS_MASTER_KEY` | Paperclip | (secret) | Encrypts the secrets you store in Paperclip. Keep it: without it they cannot be read. |
| `PAPERCLIP_DEPLOYMENT_EXPOSURE` | Paperclip | private | private: Paperclip's mode for one owner or team. The first-admin setup and Paperclip's own Claude and Codex sign-in need it. Sign-ups stay closed either way. |
| `PAPERCLIP_AUTH_DISABLE_SIGN_UP` | Paperclip | true | true: nobody can create an account from the sign-in page. Set false only while someone you trust signs up, then back to true. |
| `PAPERCLIP_MIGRATION_AUTO_APPLY` | Paperclip | true | Updates the database schema at start, including after an image update. |
| `PAPERCLIP_AUTH_RATE_LIMIT_ENABLED` | Paperclip | true | Limits repeated sign-in attempts. |
| `PAPERCLIP_DB_BACKUP_RETENTION_DAYS` | Paperclip | 7 | Shown at start; how long dumps are kept is set in Paperclip's Instance settings (default 7 daily, 4 weekly, 1 monthly). |
| `PAPERCLIP_DB_BACKUP_INTERVAL_MINUTES` | Paperclip | 60 | Minutes between dumps. |
| `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET` | Paperclip | (secret) | Signs approvals of agent tool actions. |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `TZ` | CloudCLI | - | Paperclip's TZ: the time zone of this service's clock, logs and new jobs. |
| `PORT` | CloudCLI | 3001 | CloudCLI's web port. Leave as is. |
| `PAPERCLIP_URL` | CloudCLI | - | Paperclip's private address, for the scheduled-jobs skill. |
| `CLOUDCLI_PASSWORD` | CloudCLI | (secret) | CloudCLI's password: Paperclip's ADMIN_PASSWORD. Change it there and redeploy both. Empty once deleted there: the account is kept. |
| `CLOUDCLI_USERNAME` | CloudCLI | (secret) | CloudCLI's sign-in name: Paperclip's ADMIN_EMAIL. Change it there. |
| `PAPERCLIP_PUBLIC_URL` | CloudCLI | - | Paperclip's public address, shown to Claude for links. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/paperclip`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Volume:** `/home/node`

**Category:** AI/ML · **Languages:** JavaScript, HTML, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/paperclip-w-cloudcli)
