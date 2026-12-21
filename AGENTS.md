# AGENTS.md: homelab-cluster-setup

k3s cluster lifecycle: nodes, middleware, monitoring, and day-2 patch/upgrade/restart/reset. Load the `homelab-ops` skill first.

## Setup and verify
```sh
git submodule update --init                     # inventory/ group_vars/ host_vars/ (separate repos)
ansible-playbook -i inventory/hosts.yml <pb>.yml --syntax-check
ansible-playbook -i inventory/hosts.yml <pb>.yml --list-tasks --limit test-k3s --tags <tag>
DESCHEDULER_CHART=<path-to-descheduler-0.32.2.tgz> python3 -m unittest discover -s tests
```
- There's no `ansible.cfg`, `requirements.yml` or lint config here.
- Collections needed: `kubernetes.core`, `community.general`, `community.docker`, `ansible.posix`.

## Commits
- Author every commit as `Ty Foster (<Model>)`, using the model's own display name, e.g. `GIT_AUTHOR_NAME="Ty Foster (Claude Sonnet 5.5)" GIT_COMMITTER_NAME="Ty Foster (Claude Sonnet 5.5)" git commit ...`.
- Ask before pushing; see "CI = deploy" below.

## Playbook blast radius
| Playbook | Effect | Rule |
|---|---|---|
| `deploy-middleware.yml`, `deploy-monitoring.yml` | Helm releases per tag; `run_once` on `k3s_managers` | Always `--limit <cluster>-k3s --tags <one>`. The `pihole` tag (game only) is **LAN DNS**. |
| `deploy-nodes.yml` | haproxy/keepalived VIP, prereqs (may reboot), k3s install | New nodes or a new cluster only. |
| `patch-cluster.yml` | apt full upgrade, docker volume prune, image prune, reboot | Confirm first. |
| `restart-nodes.yml` | Drains and reboots each node in turn | Confirm first. |
| `upgrade-cluster.yml` | `roles/k3s-upgrade` delegates to the global `k3s_managers[0]` (**bug**) | Don't run until the bug is fixed. |
| `reset-cluster.yml` | `hosts: k3s`; uninstalls k3s, **wipes `/var/lib/longhorn`** | Never run it yourself. |
| `test-command.yml` | Arbitrary shell on `all` | Never run it yourself. |

## CI = deploy
- **Pushing any non-main branch** that touches these paths runs the playbook on **test-k3s**: `deploy-nodes`, `deploy-middleware`, `deploy-monitoring`, `patch-cluster`, `restart-nodes`.
- **A PR to `main`** runs `deploy-full.yml`, which **resets test-k3s** and then redeploys everything.
- `patch-cluster` runs daily at 12:00 UTC.
- Before pushing, list the workflows that will fire. Ask before any push.

## Conventions
- **Roles:** `tasks/`, `handlers/`, `templates/*.j2`, `vars/main.yml`. Secrets are inline `!vault` in role `vars/`, so don't print them.
- **Helm:** chart versions are pinned as `*_helm_chart_version` in `group_vars/k3s.yml`. Bump them there, not in roles.
- **Cluster-scoped tasks:** `run_once` plus `environment: KUBECONFIG={{ kube_config_path }}`.
- **Tags:** one per component, plus `no-downtime` / `downtime`. Add both kinds of tag to new tasks.
- **Delegation:** use the cluster-specific group (`<cluster>-k3s-managers`), not `k3s_managers`, so it works under `--limit`.
- **Host names:** never build a host name from a string (`{{cluster_name}}-mgr0N…`). Look it up from groups instead.
