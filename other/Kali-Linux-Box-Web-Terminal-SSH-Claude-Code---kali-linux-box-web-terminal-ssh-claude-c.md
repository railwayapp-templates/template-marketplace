# Deploy Kali Linux Box (Web Terminal, SSH, Claude Code) on Railway

Persistent Kali Linux box with security tools, SSH and Claude Code

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kali-linux-box-web-terminal-ssh-claude-c)

## About

Kali Linux Box is a persistent Kali Linux machine in the cloud, with common security tools and the Claude Code, OpenAI Codex and opencode AI agents preinstalled. You can use it from a password-protected terminal in your browser or over SSH. Your home folder lives on a Railway volume, so your projects, logins and tools survive restarts and redeploys.

The template runs the official Kali Linux image (`kali-last-release`, pinned). On first boot it installs everything else and caches it on the volume:

- a browser terminal (ttyd) running a persistent tmux session;
- an SSH server, exposed through Railway's TCP proxy;
- Node.js and the coding agents, at pinned versions;
- the Kali tools listed in `EXTRA_PACKAGES`: nmap, sqlmap, hydra, john, nikto, gobuster, whatweb, netcat, dig and whois.

**The first boot takes 1–2 minutes. Later boots take seconds**, because nothing is downloaded again.

You work as the user `dev`, who has passwordless `sudo`. It isn't root, so `claude --dangerously-skip-permissions` works. The browser terminal reattaches to the same tmux session, so an agent keeps working after you close the tab. Variables you add to the service, such as `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `GITHUB_TOKEN`, are available in every shell.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kali Linux Box | `kalilinux/kali-last-release@sha256:cdda98c7353ef45095010e35a3dd1a45e432383a47712cf2accf5fdcbc31e635` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 7681 | Port of the browser terminal (leave as 7681) |
| `PASSWORD` | (secret) | Login password for the browser terminal and SSH (user: dev). Generated for you. |
| `DEVBOX_SETUP` | # Linux dev box for Railway (Ubuntu, Debian or Kali): boot-time setup.
# Runs on Microsoft's dev container images (mcr.microsoft.com/devcontainers/base)
# or the official Kali image. Optional EXTRA_PACKAGES are installed and cached too.
# First boot downloads tools onto the volume (1-2 min); later boots reuse them.
set -euo pipefail

NODE_VERSION=v26.14.0
TTYD_VERSION=1.7.7
AGENTS="@anthropic-ai/claude-code@2.1.337 @openai/codex@0.174.0 opencode-ai@1.19.6"
APT_PACKAGES="curl ca-certificates sudo git xz-utils procps openssh-client openssh-server tmux tini python3 python3-pip python3-venv pipx build-essential ripgrep fd-find jq htop tree unzip zip rsync nano vim less"
OPTIONAL_PACKAGES="gh"   # skipped where the distro does not ship them (Kali has no gh)

U="${DEV_USER:-dev}"
H="/home/$U"
PORT="${PORT:-7681}"
SSH_PORT="${SSH_PORT:-2222}"
C="$H/.devbox"   # tool cache on the volume (root-owned)
log() { echo "[devbox] $*"; }

if [ -z "${PASSWORD:-}" ]; then
  log "ERROR: set the PASSWORD variable (used for the browser terminal and SSH)."
  exit 1
fi

mkdir -p "$H" "$C/apt/archives/partial" "$C/apt/lists/partial" "$C/bin" "$C/tools" "$C/hostkeys"
chown root:root "$C"; chmod 755 "$C"; chmod 700 "$C/hostkeys"

# --- System packages (cached .debs and package lists on the volume) -----------
APT_OPTS=(-q -o Dir::Cache::Archives="$C/apt/archives" -o Dir::State::Lists="$C/apt/lists" -o APT::Sandbox::User=root
  -o Acquire::Retries=5 -o Acquire::http::Timeout=30 -o Acquire::https::Timeout=30
  -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold -o DPkg::Lock::Timeout=60 -o Dpkg::Options::=--force-unsafe-io)
export DEBIAN_FRONTEND=noninteractive
# Show apt's progress in the deploy logs; give up after 15 min so Railway restarts us
# (packages already downloaded stay cached on the volume).
apt_run() { timeout 900 apt-get "${APT_OPTS[@]}" "$@" 2>&1 | sed -u 's/^/[apt] /'; }
log "Installing system packages"
rm -f "$C/apt/archives/lock" "$C/apt/lists/lock"   # stale locks from a killed boot
rm -f /var/lib/man-db/auto-update                    # man-db's trigger can stall dpkg for minutes in containers
echo 'man-db man-db/auto-update boolean false' | debconf-set-selections
# Some hosts take forever to flush to disk, and package scripts call `sync`
# (seen hanging in update-shells). The container disk is thrown away on restart,
# so skip flushes while installing, like Docker's own Ubuntu images do.
dpkg-divert --local --rename --add /usr/bin/sync >/dev/null 2>&1 && ln -sf /bin/true /usr/bin/sync || true
dpkg_recover() { pkill -9 -x dpkg 2>/dev/null || true; sleep 1; timeout 300 dpkg --configure -a >/dev/null 2>&1 || true; }
if ! timeout 300 apt-get install -y --no-install-recommends --no-download "${APT_OPTS[@]}" $APT_PACKAGES >/tmp/apt.log 2>&1; then
  [ "$(tail -c 2000 /tmp/apt.log | grep -c 'Unable to locate\|has no installation candidate\|not available\|--no-download')" -gt 0 ] \
    || { log "Cached install did not finish; last output:"; tail -5 /tmp/apt.log | sed 's/^/[apt] /'; }
  dpkg_recover
  log "First boot (or package update): downloading packages, this takes 1-3 minutes"
  apt_run update || { log "ERROR: apt-get update failed or timed out"; dpkg_recover; exit 1; }
  apt_run install -y --no-install-recommends $APT_PACKAGES || { log "ERROR: package install failed or timed out"; dpkg_recover; exit 1; }
fi
# Optional and extra packages (e.g. Kali tools). Names the distro does not have are skipped.
EXTRA=""; XP="${EXTRA_PACKAGES:-}"
for p in $OPTIONAL_PACKAGES ${XP//,/ }; do
  if apt-cache "${APT_OPTS[@]}" show "$p" >/dev/null 2>&1; then EXTRA="$EXTRA $p"
  else log "WARNING: package '$p' is not available here, skipping"; fi
done
if [ -n "${EXTRA// /}" ]; then
  log "Installing extra packages: $EXTRA"
  if ! timeout 300 apt-get install -y --no-install-recommends --no-download "${APT_OPTS[@]}" $EXTRA >/tmp/apt-extra.log 2>&1; then
    dpkg_recover
    apt_run install -y --no-install-recommends $EXTRA \
      || { apt_run update && apt_run install -y --no-install-recommends $EXTRA; } \
      || { log "WARNING: some EXTRA_PACKAGES could not be installed; check the names"; dpkg_recover; }
  fi
fi
rm -f /usr/bin/sync && dpkg-divert --local --rename --remove /usr/bin/sync >/dev/null 2>&1 || true   # restore the real sync
[ -e /usr/local/bin/fd ] || ln -s "$(command -v fdfind)" /usr/local/bin/fd

# --- Node.js and ttyd (pinned binaries on the volume) -------------------------
case "$(uname -m)" in x86_64) NA=x64; TA=x86_64;; aarch64) NA=arm64; TA=aarch64;; *) log "unsupported arch"; exit 1;; esac
if [ ! -x "$C/node-$NODE_VERSION/bin/node" ]; then
  log "Downloading Node.js $NODE_VERSION"
  rm -rf "$C/node-$NODE_VERSION.tmp"; mkdir -p "$C/node-$NODE_VERSION.tmp"
  curl -fsSL --retry 5 --connect-timeout 20 --max-time 600 "https://nodejs.org/dist/$NODE_VERSION/node-$NODE_VERSION-linux-$NA.tar.xz" \
    | tar -xJ -C "$C/node-$NODE_VERSION.tmp" --strip-components=1
  rm -rf "$C/node-$NODE_VERSION"; mv "$C/node-$NODE_VERSION.tmp" "$C/node-$NODE_VERSION"
fi
ln -sfn "$C/node-$NODE_VERSION" "$C/node"
if [ ! -x "$C/bin/ttyd-$TTYD_VERSION" ]; then
  log "Downloading ttyd $TTYD_VERSION"
  curl -fsSL --retry 5 --connect-timeout 20 --max-time 300 -o "$C/bin/ttyd-$TTYD_VERSION.tmp" "https://github.com/tsl0922/ttyd/releases/download/$TTYD_VERSION/ttyd.$TA"
  chmod +x "$C/bin/ttyd-$TTYD_VERSION.tmp"; mv "$C/bin/ttyd-$TTYD_VERSION.tmp" "$C/bin/ttyd-$TTYD_VERSION"
fi
export PATH="$C/tools/bin:$C/node/bin:$PATH"

# --- Coding agents (pinned; reinstalled only when versions change) ------------
if [ "$(cat "$C/tools/.versions" 2>/dev/null)" != "$NODE_VERSION $AGENTS" ]; then
  log "Installing coding agents: $AGENTS"
  rm -rf "$C/tools"; mkdir -p "$C/tools"
  timeout 900 npm install -g --prefix "$C/tools" --no-fund --no-audit --fetch-retries=5 $AGENTS 2>&1 | sed -u 's/^/[npm] /' || { log "ERROR: installing coding agents failed or timed out"; exit 1; }
  echo "$NODE_VERSION $AGENTS" > "$C/tools/.versions"
fi

# --- User: rename the image's "vscode" user (UID 1000) to $U ------------------
if ! id "$U" >/dev/null 2>&1; then
  if id vscode >/dev/null 2>&1; then
    usermod -l "$U" -d "$H" -s /bin/bash vscode
    groupmod -n "$U" vscode
    rm -f /etc/sudoers.d/vscode
  else
    useradd -M -d "$H" -s /bin/bash -u 1000 "$U"
  fi
fi
usermod -aG sudo "$U"
echo "$U ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/devbox; chmod 440 /etc/sudoers.d/devbox
echo "$U:$PASSWORD" | chpasswd
chown "$U:$U" "$H"; chmod 755 "$H"

# --- Shell setup (written every boot: the container's own disk is reset) ------
cat > /etc/profile.d/01-devbox-path.sh <<'EOS'
case ":$PATH:" in *":$HOME/.npm-global/bin:"*) ;; *)
  export PATH="$HOME/.npm-global/bin:$HOME/.local/bin:/home/.devbox-tools-placeholder:$PATH";; esac
export NPM_CONFIG_PREFIX="$HOME/.npm-global"
export EDITOR="${EDITOR:-nano}"
export LANG="${LANG:-C.UTF-8}"
EOS
sed -i "s#/home/.devbox-tools-placeholder#$C/tools/bin:$C/node/bin#" /etc/profile.d/01-devbox-path.sh

cat > /etc/profile.d/zz-devbox-motd.sh <<'EOS'
case "$-" in *i*) ;; *) return 0 2>/dev/null || exit 0;; esac
if [ -z "$DEVBOX_MOTD_SHOWN" ]; then
  export DEVBOX_MOTD_SHOWN=1
  echo
  echo "  $( . /etc/os-release; echo "$PRETTY_NAME") dev box on Railway"
  echo "  Agents:   claude   codex   opencode      Also: $(command -v gh >/dev/null && printf 'gh, ')git, node, python3, tmux"
  echo "  Saved:    everything in $HOME (on a volume). Packages from apt are reset on redeploy."
  [ -n "$RAILWAY_TCP_PROXY_DOMAIN" ] && echo "  SSH:      ssh -p $RAILWAY_TCP_PROXY_PORT $(whoami)@$RAILWAY_TCP_PROXY_DOMAIN"
  echo "  Tip:      the browser terminal reattaches to tmux session 'main', so agents keep running."
  echo
fi
EOS

if [ ! -f "$H/.bashrc" ]; then
  log "First boot: setting up $H"
  cp -r --update=none /etc/skel/. "$H/"
  echo '[ -f /etc/profile.d/01-devbox-path.sh ] && . /etc/profile.d/01-devbox-path.sh' >> "$H/.bashrc"
  printf 'set -g mouse on\nset -g history-limit 50000\nset -g default-terminal "tmux-256color"\n' > "$H/.tmux.conf"
  mkdir -p "$H/.ssh" "$H/.npm-global" "$H/.local/bin" "$H/projects"
  chmod 700 "$H/.ssh"
  for f in .bashrc .profile .bash_logout .tmux.conf .ssh .npm-global .local projects; do
    [ -e "$H/$f" ] && chown -R "$U:$U" "$H/$f"
  done
fi

# Everything in the home folder belongs to the user (some distros' skel ships
# folders like ~/.config that would otherwise stay root-owned). Only the top level
# is checked, so this stays fast on big home folders.
find "$H" -mindepth 1 -maxdepth 1 ! -name .devbox -user root -exec chown -R "$U:$U" {} +

# Railway variables (API keys etc.) available in login shells
ENVF=/etc/profile.d/00-railway-env.sh
: > "$ENVF"
while IFS= read -r -d '' kv; do
  k="${kv%%=*}"; v="${kv#*=}"
  case "$k" in
    PASSWORD|AUTHORIZED_KEYS|DEVBOX_SETUP|HOME|USER|LOGNAME|PWD|OLDPWD|SHLVL|HOSTNAME|PATH|TERM|SHELL|_|LANG|LC_ALL|DEBIAN_FRONTEND) continue;;
  esac
  [[ "$k" =~ ^[A-Za-z_][A-Za-z0-9_]*$ ]] || continue
  printf 'export %s=%q\n' "$k" "$v" >> "$ENVF"
done < <(env -0)
chown root:"$U" "$ENVF"; chmod 640 "$ENVF"

# --- SSH ------------------------------------------------------------------------
mkdir -p /run/sshd /etc/devbox
cat > /etc/ssh/sshd_config.d/devbox.conf <<'EOS'
PermitRootLogin no
PasswordAuthentication yes
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys /etc/devbox/authorized_keys
PrintMotd no
ClientAliveInterval 60
ClientAliveCountMax 5
X11Forwarding no
EOS
printf '%s\n' "${AUTHORIZED_KEYS:-}" | tr ',' '\n' | sed '/^\s*$/d' > /etc/devbox/authorized_keys
chmod 644 /etc/devbox/authorized_keys
for t in ed25519 rsa; do
  [ -f "$C/hostkeys/ssh_host_${t}_key" ] || ssh-keygen -q -t "$t" -N '' -f "$C/hostkeys/ssh_host_${t}_key"
done
SSHD_OPTS=(-e -p "$SSH_PORT" -h "$C/hostkeys/ssh_host_ed25519_key" -h "$C/hostkeys/ssh_host_rsa_key")
[ "${SSH_PASSWORD_AUTH:-true}" = "false" ] && SSHD_OPTS+=(-o PasswordAuthentication=no)
/usr/sbin/sshd -D "${SSHD_OPTS[@]}" &

export LANG=C.UTF-8
log "Ready: browser terminal on port $PORT, SSH on port $SSH_PORT (user: $U)"
exec tini -s -- "$C/bin/ttyd-$TTYD_VERSION" -d 3 -W -p "$PORT" -c "$U:$PASSWORD" \
  -t titleFixed="dev box" -t fontSize=15 -t disableLeaveAlert=true \
  runuser -l "$U" -c "tmux new -A -s main"
 | Boot script that installs and starts the box. No need to change it. |
| `EXTRA_PACKAGES` | nmap sqlmap hydra john nikto gobuster whatweb netcat-traditional bind9-dnsutils whois | Extra apt packages to install and keep (space-separated) |
| `AUTHORIZED_KEYS` | - | Optional SSH public keys, one per line or comma-separated |
| `SSH_PASSWORD_AUTH` | (secret) | Allow SSH login with the password. Set to false for SSH keys only. |

## Configuration

- **Start command:** `/bin/bash -c 'eval "$DEVBOX_SETUP"'`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 2222
- **Volume:** `/home/dev`

**Category:** Other

[View on Railway →](https://railway.com/deploy/kali-linux-box-web-terminal-ssh-claude-c)
