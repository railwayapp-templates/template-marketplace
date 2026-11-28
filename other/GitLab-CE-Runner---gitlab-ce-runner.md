# Deploy GitLab CE + Runner on Railway

GitLab CE with shell runner, root password set at deploy, sign-up off

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gitlab-ce-runner)

## About

GitLab Community Edition is an open-source alternative to GitHub: Git repositories, merge requests, code review, issues, wikis, CI/CD pipelines and a full REST and GraphQL API, on your own infrastructure. This template runs GitLab with a self-registering GitLab Runner.

GitLab ships as one large Omnibus image that runs nginx, Rails (Puma), Sidekiq, Gitaly, PostgreSQL, Redis and sshd together. Its documented requirements start at 8 GB of memory even when tuned (16 GB by default). It keeps its encryption keys in `/etc/gitlab` apart from its data, opens sign-up to anyone on a fresh install, and needs a runner registered by hand before CI works.

This template tunes GitLab to about 3 GB idle, keeps its secrets on the same volume as its data, turns sign-up off before the deploy goes healthy, registers a runner automatically, and exposes Git over SSH through a Railway TCP proxy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GitLab | `gitlab/gitlab-ce:19.5.3-ce.0` | TCP service |
| GitLab Runner | `gitlab/gitlab-runner:v19.5.3` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | GitLab | 80 | Port GitLab's nginx listens on |
| `GITLAB_HOST` | GitLab | - | Host name in GitLab's URLs and clone links. Set it to your custom domain if you add one |
| `GITLAB_SETUP_RB` | GitLab | s = ApplicationSetting.current_without_cache || ApplicationSetting.create_from_defaults
s.signup_enabled = false
s.save!(validate: false)
puts 'railway-setup: sign-up disabled'
t = ENV['GITLAB_RUNNER_BOOTSTRAP_PAT'].to_s
root = User.find_by_username('root')
if t.length >= 20 && root && PersonalAccessToken.find_by_token(t).nil?
  attrs = { name: 'railway-runner-bootstrap', scopes: [:create_runner], expires_at: 30.days.from_now }
  attrs[:organization_id] = Organizations::Organization.first.id if PersonalAccessToken.column_names.include?('organization_id')
  pat = root.personal_access_tokens.build(attrs)
  pat.set_token(t)
  pat.save!
  puts 'railway-setup: runner bootstrap token created'
end
 | Runs once on first start: disables sign-up and creates the runner bootstrap token. Do not change |
| `GITLAB_SSH_HOST` | GitLab | - | Host shown in SSH clone links: the Railway TCP proxy (auto-configured) |
| `GITLAB_SSH_PORT` | GitLab | - | Port shown in SSH clone links: the Railway TCP proxy port (auto-configured) |
| `GITLAB_ROOT_PASSWORD` | GitLab | (secret) | Password of the root user (generated), used on first start only. Log in as root with it |
| `GITLAB_OMNIBUS_CONFIG` | GitLab | external_url "https://#{ENV['GITLAB_HOST']}"
letsencrypt['enable'] = false
nginx['listen_port'] = 80
nginx['listen_https'] = false
nginx['listen_addresses'] = ['*', '[::]']
nginx['worker_processes'] = 2
nginx['proxy_set_headers'] = { 'X-Forwarded-Proto' => 'https', 'X-Forwarded-Ssl' => 'on' }
nginx['real_ip_trusted_addresses'] = ['100.64.0.0/10', 'fd00::/8']
nginx['real_ip_header'] = 'X-Forwarded-For'
nginx['real_ip_recursive'] = 'on'
nginx['custom_gitlab_server_config'] = "location = /-/railway-ready { default_type text/plain; alias /opt/railway/ready; }\n"
gitlab_rails['trusted_proxies'] = ['100.64.0.0/10', 'fd00::/8']
gitlab_rails['gitlab_ssh_host'] = ENV['GITLAB_SSH_HOST'] unless ENV['GITLAB_SSH_HOST'].to_s.empty?
gitlab_rails['gitlab_shell_ssh_port'] = ENV['GITLAB_SSH_PORT'].to_i unless ENV['GITLAB_SSH_PORT'].to_s.empty?
puma['worker_processes'] = 0
sidekiq['concurrency'] = 10
prometheus_monitoring['enable'] = false
gitlab_kas['enable'] = false
postgresql['shared_buffers'] = '256MB'
postgresql['dynamic_shared_memory_type'] = 'mmap'
gitlab_rails['env'] = { 'MALLOC_CONF' => 'dirty_decay_ms:1000,muzzy_decay_ms:1000' }
gitaly['env'] = { 'MALLOC_CONF' => 'dirty_decay_ms:1000,muzzy_decay_ms:1000', 'GITALY_COMMAND_SPAWN_MAX_PARALLEL' => '2' } | GitLab settings (Ruby), tuned for about 3 GB of memory. Add your own lines at the end |
| `GITLAB_RUNNER_BOOTSTRAP_PAT` | GitLab | - | Token the runner service uses once to register itself (generated, create_runner scope only, expires after 30 days) |
| `GITLAB_POST_RECONFIGURE_SCRIPT` | GitLab | if [ ! -f /var/opt/gitlab/.railway-setup-done ]; then printenv GITLAB_SETUP_RB > /tmp/railway-setup.rb; if gitlab-rails runner /tmp/railway-setup.rb; then touch /var/opt/gitlab/.railway-setup-done; else echo 'railway-setup: FAILED, sign-up may be open, healthcheck will not pass'; fi; fi; if [ -f /var/opt/gitlab/.railway-setup-done ]; then (until curl -sf -o /dev/null http://127.0.0.1/-/readiness; do sleep 5; done; mkdir -p /opt/railway; date > /opt/railway/ready; echo 'railway-setup: GitLab is ready') & fi | Runs GITLAB_SETUP_RB once, then marks GitLab ready for the healthcheck. Do not change |
| `GITLAB_URL` | GitLab Runner | - | GitLab over the private network (auto-configured) |
| `RUNNER_NAME` | GitLab Runner | railway-shell | Runner name shown in GitLab |
| `RUNNER_TAGS` | GitLab Runner | shell,railway | Comma-separated runner tags. The runner also picks up untagged jobs |
| `RUNNER_START_SH` | GitLab Runner | C=/etc/gitlab-runner/config.toml
if ! grep -q '^\[\[runners\]\]' "$C" 2>/dev/null; then
  until T=$(curl -sf -X POST -H "PRIVATE-TOKEN: $GITLAB_RUNNER_BOOTSTRAP_PAT" --data runner_type=instance_type --data-urlencode "description=$RUNNER_NAME" --data run_untagged=true --data-urlencode "tag_list=$RUNNER_TAGS" "$GITLAB_URL/api/v4/user/runners" | sed -n 's/.*"token":"\([^"]*\)".*/\1/p') && [ -n "$T" ]; do echo 'runner-setup: waiting for GitLab'; sleep 30; done
  gitlab-runner register --non-interactive --url "$GITLAB_URL" --clone-url "$GITLAB_URL" --token "$T" --executor shell --name "$RUNNER_NAME" || exit 1
  echo 'runner-setup: registered'
fi
exec gitlab-runner run --user=gitlab-runner --working-directory=/home/gitlab-runner
 | Registers the runner on first start, then runs it. Do not change |
| `GITLAB_RUNNER_BOOTSTRAP_PAT` | GitLab Runner | - | Token used once to register this runner (auto-configured) |

## Configuration

- **Start command:** `/bin/bash -c "mkdir -p /var/opt/gitlab/etc-gitlab && if [ ! -L /etc/gitlab ]; then cp -an /etc/gitlab/. /var/opt/gitlab/etc-gitlab/ 2>/dev/null; rm -rf /etc/gitlab && ln -s /var/opt/gitlab/etc-gitlab /etc/gitlab; fi && exec /assets/init-container"`
- **Healthcheck:** `/-/railway-ready`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22
- **Volume:** `/var/opt/gitlab`
- **Start command:** `/bin/bash -c "printenv RUNNER_START_SH > /tmp/runner-start.sh && exec bash /tmp/runner-start.sh"`
- **Volume:** `/etc/gitlab-runner`

**Category:** Other

[View on Railway →](https://railway.com/deploy/gitlab-ce-runner)
