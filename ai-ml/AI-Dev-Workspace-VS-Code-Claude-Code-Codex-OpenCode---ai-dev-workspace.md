# Deploy AI Dev Workspace: VS Code, Claude Code, Codex, OpenCode on Railway

VS Code in your browser with three AI coding agents and PostgreSQL ready.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-dev-workspace)

## About

![code-server logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/code-server.png)

This template gives you a complete coding computer in the cloud that you open in your browser. It runs **code-server**, which is VS Code as a web page, and installs three AI coding agents for the terminal: **Claude Code**, **OpenAI Codex** and **OpenCode**. A **PostgreSQL** database is connected and ready for the apps you build. Your files, settings, extensions and sign-ins stay on a volume, so you can close the laptop and continue on another device. Versions are pinned: code-server 4.151.0 and Node.js 24.

---

**Works on any device.** A browser is enough, including on a tablet.

**Agents keep running.** The terminal lives on the server and waits up to about three hours for you to reconnect, so a task continues when your laptop sleeps.

**Bring your own account.** Each agent uses your own subscription or API key. Nothing is shared.

**Preview your apps.** An app on port 3000 opens under `/proxy/3000/` on the same domain, behind the same password.

**Away from your computer.** The agents work inside the container, not on your laptop's files.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.7-alpine` | Database |
| Workspace | `codercom/code-server:4.151.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | app | Database created on first start for your apps. |
| `POSTGRES_USER` | Postgres | (secret) | Database user name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated for you. |
| `PORT` | Workspace | 8080 | Port of the editor. Railway's health check uses it too. |
| `AI_TOOLS` | Workspace | @anthropic-ai/claude-code@2.1.358 @openai/codex@0.180.0 opencode-ai@1.19.6 | AI coding tools to install from npm, with versions, separated by spaces. |
| `PASSWORD` | Workspace | (secret) | Password to open the editor. Generated for you. Copy it after the deploy. |
| `DATABASE_URL` | Workspace | - | Private address of the PostgreSQL database for your apps. |
| `NODE_VERSION` | Workspace | 24.24.0 | Node.js version installed on the volume. |
| `SETUP_SCRIPT` | Workspace | #!/bin/bash
# Runs on every start. Tools live on the volume, so they are installed once and kept.
set -u
H=/home/coder; N=$H/.tools/node; LOG=$H/setup.log
mkdir -p $H/project $H/.tools $H/.local/bin
export HOME=$H PATH=$N/bin:$H/.local/bin:$PATH NPM_CONFIG_UPDATE_NOTIFIER=false NPM_CONFIG_CACHE=/tmp/npm-cache
if [ "$(cat $H/.tools/node.version 2>/dev/null)" != "$NODE_VERSION" ]; then
  A=$(dpkg --print-architecture | sed s/amd64/x64/); F=node-v$NODE_VERSION-linux-$A
  cd /tmp && curl -fsSLO https://nodejs.org/dist/v$NODE_VERSION/$F.tar.gz && curl -fsSL https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt | grep " $F.tar.gz\$" | sha256sum -c - \
  && rm -rf $N && mkdir -p $N && tar xzf $F.tar.gz -C $N --strip-components=1 && rm $F.tar.gz && echo $NODE_VERSION > $H/.tools/node.version
fi
for p in $AI_TOOLS; do
  n=${p%@*}; [ -n "$n" ] || n=$p
  if [ ! -d "$N/lib/node_modules/$n" ] || [ "$(cat "$H/.tools/$(echo $p | tr / _).ok" 2>/dev/null)" != "$p" ]; then
    npm install -g "$p" && echo "$p" > "$H/.tools/$(echo $p | tr / _).ok"
  fi
done
grep -q .tools/node/bin $H/.bashrc 2>/dev/null || cat >> $H/.bashrc <<'RC'
export PATH=$HOME/.tools/node/bin:$HOME/.local/bin:$PATH
RC
[ -f $H/project/README.md ] || cat > $H/project/README.md <<'MD'
# Your AI workspace

Open a terminal and start one of the installed assistants:

- claude    (Claude Code)
- codex     (OpenAI Codex)
- opencode  (OpenCode, works with many providers)

Files in /home/coder are kept when the service restarts.
To see a web app you run on port 3000, open /proxy/3000/ on this domain.
The PostgreSQL address is in the DATABASE_URL variable.
MD
B=""; for c in node claude codex opencode; do V=$($c --version 2>&1 | head -1) && [ -n "$V" ] && command -v $c >/dev/null && echo "ready: $c $V" || B="$B $c"; done
[ -z "$B" ] && echo "setup finished" || echo "setup INCOMPLETE, not working:$B (restart the service to try again)"
 | Script that installs Node.js and the AI tools on start. Change it only if you know Bash. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -c "chown coder:coder /home/coder; printenv SETUP_SCRIPT > /tmp/setup.sh; chmod 755 /tmp/setup.sh; [ -f /home/coder/.bashrc ] || cp /etc/skel/.bashrc /etc/skel/.profile /home/coder/; chown coder:coder /home/coder/.bashrc /home/coder/.profile; sudo -E -H -u coder /bin/bash -c '/bin/bash /tmp/setup.sh > /home/coder/setup.log 2>&1; cat /home/coder/setup.log' & exec sudo -E -H -u coder dumb-init code-server --bind-addr 0.0.0.0:$PORT --auth password --disable-telemetry --disable-update-check /home/coder/project"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/coder`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/ai-dev-workspace)
