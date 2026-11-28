# Deploy GitLab CE on Railway

Self-hosted GitLab CE: Git, merge requests and CI/CD. GitHub alternative.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gitlab-ce-self-hosted)

## About

![GitLab logo](https://gitlab.com/gitlab-com/gitlab-artwork/-/raw/master/logo/logo-extra-whitespace.png)

GitLab Community Edition is the free, MIT-licensed edition of GitLab, with **24,000+ GitHub stars** on its mirror: Git hosting, merge requests with code review, issues, wikis and built-in CI/CD in one app. This template runs the official GitLab image on Railway with HTTPS and Git over SSH. GitLab.com Premium is $29 per user per month — self-hosting CE removes per-seat pricing and keeps your code on infrastructure you control.

---

GitLab is a big application: a self-managed install normally means a VM, a reverse proxy, TLS certificates, SSH port mapping, backups and a long first boot. Getting clone URLs, SSH ports and HTTPS to agree is where most setups go wrong.

On Railway, the template wires `external_url` to your Railway domain, sets SSH clone URLs to the TCP proxy's host and port, generates the root password, and gives the first boot up to 30 minutes to finish before health checks count. Shutdowns get two minutes so GitLab stops cleanly.

**GitLab needs a lot of memory.** GitLab's own requirements start at 8 GB of RAM even for memory-constrained installs, and recommend 16 GB. The template runs Puma in single-process mode to save memory, but expect the service to use several gigabytes and budget accordingly; Railway Pro gives more headroom than Hobby. For a small team that only needs Git and pull requests, a lighter server like Gitea may be cheaper.

Typical cost: **~$40–80/month** on Railway, depending on memory use and team size, with unlimited users. GitLab.com Premium is $29 per user per month, so a 5-person team pays $145/month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GitLab | `gitlab/gitlab-ce:19.5.0-ce.0` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | [Do not change] Port GitLab's web server listens on. |
| `GITLAB_HOST` | - | Domain GitLab uses in its links and HTTPS clone URLs. |
| `GITLAB_SSH_HOST` | - | [Do not change] Host in SSH clone URLs. |
| `GITLAB_SSH_PORT` | - | [Do not change] Port in SSH clone URLs. |
| `GITLAB_PUMA_WORKERS` | 0 | Web worker processes; 0 runs a single process. |
| `GITLAB_ROOT_PASSWORD` | (secret) | Password for the root user, applied once when GitLab first starts. Change it inside GitLab afterwards. |
| `GITLAB_OMNIBUS_CONFIG` | external_url 'https://' + ENV['GITLAB_HOST']; nginx['listen_port'] = 80; nginx['listen_https'] = false; nginx['proxy_set_headers'] = { 'X-Forwarded-Proto' => 'https', 'X-Forwarded-Ssl' => 'on' }; nginx['real_ip_trusted_addresses'] = ['100.64.0.0/10', 'fd00::/8']; nginx['real_ip_header'] = 'X-Forwarded-For'; nginx['real_ip_recursive'] = 'on'; gitlab_rails['trusted_proxies'] = ['100.64.0.0/10', 'fd00::/8']; letsencrypt['enable'] = false; gitlab_rails['initial_root_password'] = ENV['GITLAB_ROOT_PASSWORD']; gitlab_rails['gitlab_ssh_host'] = ENV['GITLAB_SSH_HOST'] unless ENV['GITLAB_SSH_HOST'].to_s.empty?; gitlab_rails['gitlab_shell_ssh_port'] = ENV['GITLAB_SSH_PORT'].to_i unless ENV['GITLAB_SSH_PORT'].to_s.empty?; puma['worker_processes'] = ENV.fetch('GITLAB_PUMA_WORKERS', '0').to_i; sidekiq['concurrency'] = ENV.fetch('GITLAB_SIDEKIQ_CONCURRENCY', '10').to_i; postgresql['dynamic_shared_memory_type'] = 'mmap'; postgresql['shared_buffers'] = '256MB'; prometheus_monitoring['enable'] = false; gitlab_kas['enable'] = false; gitlab_rails['env'] = { 'MALLOC_CONF' => 'dirty_decay_ms:1000,muzzy_decay_ms:1000' }; gitaly['env'] = { 'MALLOC_CONF' => 'dirty_decay_ms:1000,muzzy_decay_ms:1000', 'GITALY_COMMAND_SPAWN_MAX_PARALLEL' => '2' } | GitLab settings (gitlab.rb lines, separated by semicolons). Add your own at the end. |
| `GITLAB_SIDEKIQ_CONCURRENCY` | 10 | Background job threads. |

## Configuration

- **Start command:** `/bin/bash -c 'set -e; mkdir -p /var/opt/gitlab/etc-gitlab; if [ ! -L /etc/gitlab ]; then cp -an /etc/gitlab/. /var/opt/gitlab/etc-gitlab/ 2>/dev/null || true; rm -rf /etc/gitlab; ln -s /var/opt/gitlab/etc-gitlab /etc/gitlab; fi; set +e; /assets/init-container & child=$!; trap "gitlab-ctl stop sidekiq; gitlab-ctl stop puma; gitlab-ctl stop; rc=\$?; kill -TERM $child 2>/dev/null; wait $child; exit \$rc" TERM; wait $child'`
- **Healthcheck:** `/users/sign_in`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22
- **Volume:** `/var/opt/gitlab`

**Category:** Other

[View on Railway →](https://railway.com/deploy/gitlab-ce-self-hosted)
