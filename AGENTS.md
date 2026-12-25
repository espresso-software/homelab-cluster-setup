# homelab-cluster-setup

k3s lifecycle playbooks at root: `deploy-nodes.yml`, `deploy-middleware.yml`, `deploy-monitoring.yml`, `patch-cluster.yml`, `upgrade-cluster.yml`, `restart-nodes.yml`, `reset-cluster.yml`, `test-command.yml`; roles in `roles/` (k3s-*, cilium, metallb, traefik, longhorn, cert-manager, descheduler, haproxy, helm, pihole, prometheus, loki, grafana, node-exporter); tests in `tests/` (only `test_descheduler.py`). Workspace doc: `~/Projects/espresso-software/AGENTS.md`; skill `homelab-ops`.

## Triggers (`.github/workflows/`)
- All lifecycle workflows (`deploy-full/nodes/middleware/monitoring`, `patch-cluster`, `restart-nodes`, `upgrade-cluster`, `reset-cluster`) are `workflow_dispatch` (plus `workflow_call` where reused). No push or PR triggers; cluster choices are `test-k3s`/`game-k3s` only, never `all`.
- `patch-cluster.yml` also keeps its daily cron `0 12 * * *` (defaults to `test-k3s`).
- `reset-cluster.yml`: dispatch/`workflow_call`, job runs only for `test-k3s`; the playbook requires `--limit test-k3s -e target_cluster=test-k3s` (checked in the plays' `hosts:` expressions, so even `--syntax-check` needs them; `test-command.yml` needs `--limit <one cluster>`).
- `lint.yml`: push (non-`main`), PR and dispatch; GitHub-hosted, no secrets, no submodules, contacts no hosts.

These triggers apply only once this change is on the branch being pushed; `origin/main` and older branches still carry push/PR triggers that run playbooks on real hosts. Before any push/PR, re-read `on:` in every workflow, name what will run, and ask first.

## Validate
- `DESCHEDULER_CHART=<tgz> python3 -m unittest discover -s tests` (chart path: unverified, supply your own). Needs the python `ansible` and `yaml` packages, `helm`, and an initialised `group_vars` submodule (tests read `group_vars/k3s.yml`); cannot run as-is on this workstation.
- `ansible` is not installed locally: syntax-check/`--check` cannot run. Ladder is in the skill.
- Never run a playbook without `--limit` naming one cluster. `reset-cluster.yml` (also needs `-e target_cluster=test-k3s`, and only `test-k3s` is allowed) and `test-command.yml` now refuse to start without it; other playbooks still run on every matching cluster when unlimited.

## Traps (from FINDINGS, not re-verified here)
- `roles/k3s-upgrade` delegates to `groups['k3s_managers'][0]` (global group), may drain via the wrong cluster.
- `k3s-patching`/`k3s-restart` build manager names with `pl` only for `game`; break on `proxy`.
- Pi-hole is `roles/pihole`: edit the primary only (orbital-sync overwrites the secondary).
