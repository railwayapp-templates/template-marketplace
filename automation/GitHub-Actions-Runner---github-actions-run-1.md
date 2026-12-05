# Deploy GitHub Actions Runner on Railway

Deploy GitHub Actions Runner on Railway. Self-hosted CI runner. One click.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/github-actions-run-1)

## About

GitHub Actions Runner is the agent that picks up and runs your GitHub Actions jobs. This template runs a self-hosted runner on the official image, configured only with variables, with no custom image or extra repo.

On every start the service asks the GitHub API for a short-lived registration token using your access token, registers a uniquely named runner and starts listening for jobs. The registration token is never stored. When Railway stops the container on a redeploy or restart, the runner waits for the running job to finish and then removes itself from GitHub, so offline runners don't pile up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GitHub Actions Runner | `ghcr.io/actions/actions-runner:latest` | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `GH_REPO` | - | Repository name (repo scope only) |
| `GH_OWNER` | - | GitHub user or organization name |
| `RUNNER_NAME` | railway | Runner name prefix |
| `ACCESS_TOKEN` | (secret) | Required: GitHub token with runner admin permissions (repo or org) |
| `RUNNER_GROUP` | - | Runner group (org scope only) |
| `RUNNER_SCOPE` | repo | Runner scope: repo or org |
| `RUNNER_LABELS` | railway | Extra runner labels (comma-separated) |
| `RUNNER_SCRIPT` | #!/usr/bin/env bash
# GitHub Actions self-hosted runner bootstrap for Railway.
# Runs inside ghcr.io/actions/actions-runner:latest (user "runner", workdir /home/runner).
# Stored in the template variable RUNNER_SCRIPT; Start Command: bash -c 'eval "$RUNNER_SCRIPT"'
#
# Inputs (env): ACCESS_TOKEN (secret, required), RUNNER_SCOPE (repo|org), GH_OWNER, GH_REPO,
#   RUNNER_NAME, RUNNER_LABELS, RUNNER_GROUP, RUNNER_EPHEMERAL, RUNNER_CLEAN_STALE,
#   RUNNER_DISABLE_UPDATE, GITHUB_API_URL, GITHUB_WEB_URL
set -u

# ---- stage 1: take the PAT out of the process environment -------------------
# Job steps run as the same user and inherit/can read the runner's environment
# (also /proc/<ppid>/environ), so re-exec without ACCESS_TOKEN and hand it over
# through a private pipe that is read once and closed.
if [ -z "${RUNNER_STAGE2:-}" ]; then
  [ -n "${ACCESS_TOKEN:-}" ] || { echo "[runner] ACCESS_TOKEN is empty" >&2; exit 1; }
  [ -n "${RUNNER_SCRIPT:-}" ] || { echo "[runner] RUNNER_SCRIPT is empty" >&2; exit 1; }
  exec 9< <(printf '%s\n' "$ACCESS_TOKEN")
  exec env -u ACCESS_TOKEN -u RUNNER_SCRIPT RUNNER_STAGE2=1 bash -c "$RUNNER_SCRIPT"
fi
IFS= read -r -u 9 GH_PAT; exec 9<&-

log() { echo "[runner] $*"; }
die() { echo "[runner] ERROR: $*" >&2; exit 1; }

API="${GITHUB_API_URL:-https://api.github.com}"
WEB="${GITHUB_WEB_URL:-https://github.com}"
SCOPE="${RUNNER_SCOPE:-repo}"
OWNER="${GH_OWNER:-}"
REPO="${GH_REPO:-}"
PREFIX="${RUNNER_NAME:-railway}"
LABELS="${RUNNER_LABELS:-railway}"
GROUP="${RUNNER_GROUP:-}"
EPHEMERAL="${RUNNER_EPHEMERAL:-true}"
CLEAN_STALE="${RUNNER_CLEAN_STALE:-true}"
NOUPDATE="${RUNNER_DISABLE_UPDATE:-false}"

[ -n "$GH_PAT" ] || die "ACCESS_TOKEN is empty"
[ -n "$OWNER" ] || die "GH_OWNER is required (user/org that owns the repo, or the org name)"
case "$SCOPE" in
  repo) [ -n "$REPO" ] || die "GH_REPO is required when RUNNER_SCOPE=repo"
        API_PATH="repos/$OWNER/$REPO"; RUNNER_URL="$WEB/$OWNER/$REPO" ;;
  org)  API_PATH="orgs/$OWNER"; RUNNER_URL="$WEB/$OWNER" ;;
  *)    die "RUNNER_SCOPE must be 'repo' or 'org' (got '$SCOPE')" ;;
esac

cd "${RUNNER_HOME:-/home/runner}" || die "runner directory not found"
TMP="$(mktemp)"; trap 'rm -f "$TMP"' EXIT
RUN_PID=""

# api METHOD PATH -> sets CODE (HTTP status) and prints body to $TMP. PAT goes via stdin, not argv.
api() {
  CODE="$(printf 'Authorization: Bearer %s\n' "$GH_PAT" | curl -sS -m 30 -X "$1" -H @- \
    -H 'Accept: application/vnd.github+json' -H 'X-GitHub-Api-Version: 2022-11-28' \
    -o "$TMP" -w '%{http_code}' "$API/$2" 2>/dev/null)" || CODE=000
}

# gh_token registration|remove -> prints a short-lived token (valid 1h); never stored in a variable of the template
gh_token() {
  local i
  for i in 1 2 3; do
    api POST "$API_PATH/actions/runners/$1-token"
    case "$CODE" in
      201) jq -r .token "$TMP"; return 0 ;;
      401|403|404) echo "[runner] GitHub API $CODE on $API_PATH ($(jq -r .message "$TMP" 2>/dev/null)). Check ACCESS_TOKEN permissions / GH_OWNER / GH_REPO." >&2; return 2 ;;
    esac
    echo "[runner] GitHub API returned $CODE, retrying ($i/3)..." >&2; sleep 5
  done
  return 1
}

deregister() {
  [ -f .runner ] || return 0
  local rt id
  log "deregistering runner from GitHub"
  if rt="$(gh_token remove)" && [ -n "$rt" ] && ./config.sh remove --token "$rt"; then return 0; fi
  id="$(runner_id)"
  if [ -n "$id" ]; then api DELETE "$API_PATH/actions/runners/$id"; log "DELETE runner $id -> HTTP $CODE"; fi
  rm -f .runner .credentials .credentials_rsaparams
  return 0
}

# Best-effort: drop offline runners left behind by killed containers (same name prefix only)
clean_stale() {
  [ "$CLEAN_STALE" = "true" ] || return 0
  api GET "$API_PATH/actions/runners?per_page=100"
  [ "$CODE" = "200" ] || { log "stale cleanup skipped (HTTP $CODE)"; return 0; }
  local id
  for id in $(jq -r --arg p "$PREFIX-" '.runners[] | select((.name|startswith($p)) and .status=="offline" and (.busy|not)) | .id' "$TMP"); do
    api DELETE "$API_PATH/actions/runners/$id"; log "removed stale offline runner $id -> HTTP $CODE"
  done
}

register() {
  local rt name args
  rt="$(gh_token registration)" || return 1
  name="$PREFIX-$(tr -dc 'a-z0-9' </dev/urandom | head -c 6)"
  rm -f .runner .credentials .credentials_rsaparams
  args=(--unattended --replace --url "$RUNNER_URL" --token "$rt" --name "$name")
  [ -n "$LABELS" ] && args+=(--labels "$LABELS")
  [ "$EPHEMERAL" = "true" ] && args+=(--ephemeral)
  [ "$NOUPDATE" = "true" ] && args+=(--disableupdate)
  [ "$SCOPE" = "org" ] && [ -n "$GROUP" ] && args+=(--runnergroup "$GROUP")
  log "registering '$name' at $RUNNER_URL (ephemeral=$EPHEMERAL)"
  ./config.sh "${args[@]}"
}

# Called on SIGTERM/SIGINT (Railway redeploy/stop). If a job is running, give it up to DRAIN seconds to finish.
DRAIN="${RUNNER_DRAIN_SECONDS:-$(( ${RAILWAY_DEPLOYMENT_DRAINING_SECONDS:-0} > 20 ? RAILWAY_DEPLOYMENT_DRAINING_SECONDS - 20 : 0 ))}"
runner_id() { sed 's/^\xEF\xBB\xBF//' .runner 2>/dev/null | jq -r '.agentId // empty' 2>/dev/null; }

shutdown() {
  trap '' TERM INT
  log "signal received, stopping (drain budget ${DRAIN}s)"
  if [ -n "$RUN_PID" ] && kill -0 "$RUN_PID" 2>/dev/null; then
    local id waited=0
    id="$(runner_id)"
    while [ -n "$id" ] && [ "$waited" -lt "$DRAIN" ] && kill -0 "$RUN_PID" 2>/dev/null; do
      api GET "$API_PATH/actions/runners/$id"
      [ "$CODE" = "200" ] && [ "$(jq -r '.busy' "$TMP")" = "true" ] || break
      log "job in progress, waiting (${waited}s/${DRAIN}s)"; sleep 5; waited=$(( waited + 5 ))
    done
    kill -0 "$RUN_PID" 2>/dev/null && { kill -TERM "$RUN_PID"; wait "$RUN_PID"; }
  fi
  deregister
  exit 0
}
trap shutdown TERM INT

clean_stale
while :; do
  register || { rc=$?; deregister; die "registration failed (exit $rc)"; }
  ./run.sh &
  RUN_PID=$!
  wait "$RUN_PID"; rc=$?
  RUN_PID=""
  log "runner process exited with $rc"
  deregister
  if [ "$EPHEMERAL" != "true" ]; then
    # exit non-zero so Railway's "On Failure" restart policy re-registers a fresh runner
    exit $(( rc == 0 ? 1 : rc ))
  fi
  rm -rf ./_work/* 2>/dev/null
  sleep 3
done | Startup script (do not edit) |
| `RUNNER_EPHEMERAL` | true | Ephemeral runner (one job per registration) |
| `RUNNER_CLEAN_STALE` | true | Remove stale offline runners on start |
| `RUNNER_DISABLE_UPDATE` | false | Disable runner self-update |

## Configuration

- **Start command:** `bash -c 'eval "$RUNNER_SCRIPT"'`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/github-actions-run-1)
