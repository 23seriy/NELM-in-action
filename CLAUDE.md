# CLAUDE.md — Nelm in Action

## Project Overview

Hands-on demo of **Nelm** — the modern Helm 4 alternative — on a local Minikube cluster. Uses an NBA Scores API to showcase terraform plan-like diffs, continuous deployment logging, save/apply workflows, auto-rollback, and more.

## Tech Stack

- **App**: Python/Flask (scores-api)
- **Platform**: Minikube (profile: `nelm-demo`)
- **Tool**: Nelm CLI (installed to `~/.local/bin`)
- **Charts**: Standard Helm chart format (Nelm-compatible)
- **Container**: Docker (images built inside Minikube's Docker daemon)

## Project Structure

```
apps/                  # Application source code
  scores-api/          # NBA Scores API (Flask, Python 3.15)
    app.py             # v1: basic scores, v2: + play-by-play (env toggle)
charts/                # Helm charts (standard format, Nelm-compatible)
  scores-api/
    Chart.yaml
    values.yaml
    templates/         # deployment, service, configmap, _helpers
nelm/                  # Nelm-specific value overrides
  values-v2-upgrade.yaml   # Upgrade to v2 with play-by-play
  values-scale-up.yaml     # Scale to 5 replicas
  values-broken.yaml       # Broken image for auto-rollback demo
k8s/                   # Base Kubernetes manifests (namespace)
scripts/               # Numbered automation scripts (01–05)
```

## Scripts Convention

All scripts are in `scripts/` and numbered sequentially:
- `01-install-prerequisites.sh` — Installs minikube, kubectl via Homebrew
- `02-start-cluster.sh` — Creates Minikube cluster and downloads Nelm CLI
- `03-deploy.sh` — Builds images and deploys via `nelm release install`
- `04-demo-scenarios.sh` — Interactive walkthrough of Nelm features
- `05-teardown.sh` — Destroys cluster (has confirmation prompt)

Scripts use `#!/usr/bin/env bash` and `set -euo pipefail`.

## Key Concepts

- **Plan before deploy**: `nelm release plan install` shows diffs (like `terraform plan`)
- **Save/apply workflow**: `--save-plan=plan.gz` then `--use-plan=plan.gz`
- **Continuous logging**: Nelm streams pod logs and events during deploy
- **Auto-rollback**: `--auto-rollback` with `--resource-readiness-timeout` reverts on failure
- **Remote charts**: `NELM_FEAT_REMOTE_CHARTS=true` enables OCI registry deploys
- Charts use `werf.io/show-service-messages: "true"` annotation for event streaming
- Use `--resource-readiness-timeout` (not `--timeout`) with `--auto-rollback`

## Conventions

- All Kubernetes resources use the `nelm-demo` namespace
- Nelm CLI is installed to `~/.local/bin` (must be on PATH)
- Helm charts are standard format — interchangeable between Helm and Nelm
- Emoji prefixes in script output for readability (⚓, ✅, 🗑️)
- Docker images are built locally in Minikube's Docker daemon (no registry push)
- `plan.gz` in repo root is a saved plan file (gitignored via `*.gz`)
