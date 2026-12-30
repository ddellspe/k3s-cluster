---
name: image-updater
description: >-
  Audits, updates, and verifies container images across k3s-cluster Kubernetes manifests,
  respecting critical inter-service dependencies like Open-WebUI and Playwright version pairing,
  multi-architecture (ARM64/AMD64) compatibility, CRD migrations, and APU hardware requirements.
---

# Kubernetes Cluster Image Updater

This skill defines the operational runbook, rules, and end-to-end automation for auditing, upgrading, and verifying container images across the `k3s-cluster` repository.

## Fully Automated Upgrade (Single Command)

To audit, update manifests, apply CRDs, roll out deployments, verify cluster endpoints, and commit/push changes in a **single automated run**:

```bash
.agents/skills/image-updater/scripts/upgrade-all.sh
```

> [!IMPORTANT]
> **For Agents**: When the user requests an upgrade of container images, invoke this single script directly with `BypassSandbox: true` (or `--dry-run` if only an audit/preview is requested). This performs the complete workflow in one operation and avoids excessive roundtrips and manual user approval interventions.

### Useful CLI Options:
- `.agents/skills/image-updater/scripts/upgrade-all.sh --dry-run`: Preview updates without altering manifests or cluster state.
- `.agents/skills/image-updater/scripts/upgrade-all.sh --check`: Output the current vs latest status table only.
- `.agents/skills/image-updater/scripts/upgrade-all.sh --no-push`: Apply and commit locally, but skip `git push`.
- `.agents/skills/image-updater/scripts/upgrade-all.sh --no-commit`: Apply and verify rollouts, but skip git operations.

---

## Quick Audit (Read-Only)

Run the automated update checker script to view available updates:
```bash
.agents/skills/image-updater/scripts/check-updates.sh
```

---

## Critical Inter-Service Dependencies & Rules

### 1. Open-WebUI and Playwright Version Coupling
Open-WebUI uses Playwright for web scraping and browsing capabilities. Playwright enforces strict driver protocol compatibility between its Python client library and the remote browser server.

- **Constraint**: The `image:` tag in [llm/playwright/deployment.yaml](file:///mnt/c/Users/david/workspace/k3s-cluster/llm/playwright/deployment.yaml) (`mcr.microsoft.com/playwright/python:v<VERSION>-noble`) **MUST** match the `playwright==<VERSION>` dependency pinned inside Open-WebUI's `pyproject.toml` or `requirements.txt`.
- **How to verify**:
  ```bash
  curl -s "https://raw.githubusercontent.com/open-webui/open-webui/<TARGET_TAG>/pyproject.toml" | grep -i playwright
  ```
- **Rule**: Never update Playwright independently to a newer version than Open-WebUI supports. Only upgrade Playwright when Open-WebUI is upgraded and bumps its pinned dependency.

### 2. Open-WebUI Startup Patches
Open-WebUI runs custom startup patches defined in [llm/open-webui/configmap-patch.yaml](file:///mnt/c/Users/david/workspace/k3s-cluster/llm/open-webui/configmap-patch.yaml) (e.g. aspect ratio preservation for FLUX.2, LiteLLM audio routing, and SQLite config persistence).
- When upgrading Open-WebUI, verify that target files (such as `open_webui/routers/images.py` and `open_webui/routers/audio/__init__.py`) still match expected patterns.
- Ensure the patch script gracefully handles path transitions (e.g., `audio.py` turning into package `audio/__init__.py`).

### 3. Actions Runner Controller (ARC), Runner ScaleSets & CRDs
The GitHub Actions Runner ScaleSet Controller ([dev-infra/actions-runner/controller/deployment.yaml](file:///mnt/c/Users/david/workspace/k3s-cluster/dev-infra/actions-runner/controller/deployment.yaml)) manages ephemeral runner sets. Upgrading it involves a three-way synchronization:

- **CRD Schema Updates (Server-Side Apply Required)**:
  Upstream CRD definitions exceed the 256KB annotation limit for client-side `kubectl apply`. Always apply them using server-side apply:
  ```bash
  for crd in autoscalinglisteners autoscalingrunnersets ephemeralrunners ephemeralrunnersets; do
    kubectl apply --server-side=true --force-conflicts -f "https://raw.githubusercontent.com/actions/actions-runner-controller/gha-runner-scale-set-<NEW>/charts/gha-runner-scale-set-controller/crds/actions.github.com_${crd}.yaml"
  done
  ```
- **CLI Flag Migration in Controller Deployment**:
  Check release notes for deprecated or split CLI flags. For example, in ARC 0.15.0:
  - `--runner-max-concurrent-reconciles` was removed in favor of granular flags: `--autoscaling-runner-set-max-concurrent-reconciles=2`.
  - `--update-strategy=immediate` was removed due to native in-place updates.
  - Leaving deprecated flags in `args` will cause the manager pod to fail with `flag provided but not defined`.
- **Runner ScaleSet Version Label Lock (`app.kubernetes.io/version`)**:
  ARC enforces strict version parity between the controller build and runner manifests.
  In [dev-infra/actions-runner/runners/runner-amd64.yaml](file:///mnt/c/Users/david/workspace/k3s-cluster/dev-infra/actions-runner/runners/runner-amd64.yaml) and [runner-arm64.yaml](file:///mnt/c/Users/david/workspace/k3s-cluster/dev-infra/actions-runner/runners/runner-arm64.yaml), all occurrences of:
  ```yaml
  app.kubernetes.io/version: "<VERSION>"
  ```
  **MUST** be updated to match the new controller version. If mismatched, the controller will delete the `AutoscalingRunnerSet` with the error:
  `"Autoscaling runner set version doesn't match the build version. Deleting the resource."`

### 4. Kubernetes Helper Utilities Alignment
Manifests executing direct `kubectl` operations (such as [infra/pod-remediator/deployment.yaml](file:///mnt/c/Users/david/workspace/k3s-cluster/infra/pod-remediator/deployment.yaml), [infra/tls-sync/cronjob.yaml](file:///mnt/c/Users/david/workspace/k3s-cluster/infra/tls-sync/cronjob.yaml), and [system-upgrade/cronjob.yaml](file:///mnt/c/Users/david/workspace/k3s-cluster/system-upgrade/cronjob.yaml)) use `alpine/k8s:<version>`.
- **Rule**: Track the active Kubernetes version of the cluster nodes (`status.nodeInfo.kubeletVersion`, e.g., `1.37.1`). Do not use outdated kubectl binaries that could lack modern CLI flags or admission schema support.

### 5. Multi-Architecture Compatibility (ARM64 + AMD64)
- Nodes `coupe`, `highball`, `rocks` (Raspberry Pi 4), `well` (Raspberry Pi 5), and `still` (NVIDIA DGX Spark GB10) are `linux/arm64`.
- Node `distiller` (AMD Strix Halo APU) is `linux/amd64`.
- Any image running cluster-wide (DaemonSets like `node-exporter`, controller pods, ingress, storage provisioner) or scheduled to `well` / `still` MUST have multi-architecture OCI manifests supporting `arm64` (and `amd64` where cluster-wide).

### 6. Hardware-Specific GPU Images (`distiller` ROCm & `still` Blackwell GB10)
- **AMD Strix Halo (`distiller`, `linux/amd64`, GFX1151):** Images like `vllm-openai-rocm` (`laya`) are built with specific AMD ROCm toolchains compatible with RDNA 3.5. Do not blindly update without empirical ROCm hardware verification.
- **NVIDIA DGX Spark GB10 (`still`, `linux/arm64`, SM121 / CUDA 13.5):**
  - `llm/llm-gemma/deployment.yaml` and `llm/llm-muse-glimmer/deployment.yaml` are unified on `docker.io/vllm/vllm-openai:cu135-nightly` (multi-arch `arm64` + CUDA 13.5). Do **not** switch to plain `:latest` or CUDA 12.x tags—Blackwell `sm_121` NVFP4 and Muse-Glimmer-1.5 (`nvfp4_swa_fp8` KV cache + NVFP4 embedding support) require CUDA 13.5 (`cu135`) and vLLM `>= 0.36`. Migrate both deployments together once a mainline stable `cu135` release is available and verified on `still`.
  - `llm/llm-flux2/deployment.yaml` runs `black-forest-labs/FLUX.2-dev-NVFP4` via a custom FastAPI/`diffusers` server ([llm/llm-flux2/configmap.yaml](file:///mnt/c/Users/david/workspace/k3s-cluster/llm/llm-flux2/configmap.yaml)) inside `docker.io/vllm/vllm-omni:latest` (which provides `diffusers 0.42+` + FlashInfer `mm_fp4` for Blackwell `sm_121`). Verify `BFLNVFP4Linear` nibble/scale compatibility if ever bumping the base image.
  - `infra/nvidia-device-plugin/daemonset.yaml` (`nvcr.io/nvidia/k8s-device-plugin`) **MUST** stay at `v0.17.4+` (currently `v0.20.2`); older releases crash on GB10’s Unified Memory Architecture (`error getting device memory: Not Supported`).

### 7. Databases
- PostgreSQL instances (`llm/postgres` and `buyoutyourcoach/postgres`) use `postgres:17-alpine`.
- Minor patch updates within the 17.x line occur automatically when restarted. Do not bump major versions (e.g., to 18) without running `pg_upgrade` or data migration.

---

## Step-by-Step Update Workflow

1. **Audit & Plan**:
   Run `.agents/skills/image-updater/scripts/check-updates.sh` to determine eligible candidates.

2. **Verify Architecture & Pairing**:
   - Confirm target tags exist and support the required architectures.
   - For Open-WebUI, verify Playwright compatibility.

3. **Apply Manifest Edits**:
   Update image tags in the relevant YAML manifests (`deployment.yaml`, `daemonset.yaml`, `cronjob.yaml`).

4. **Deploy & Rollout Verification**:
   Ensure sub-kustomizations explicitly specify `namespace:` (e.g. `namespace: kube-system` in `infra/pod-remediator/kustomization.yaml`) so resources don't accidentally deploy to the context's default namespace when applying subdirectories independently.
   Apply manifests via kustomize:
   ```bash
   kubectl apply -k <directory>/
   ```
   Watch the rollout:
   ```bash
   kubectl rollout status deployment/<name> -n <namespace> --timeout=180s
   ```

5. **Health & Log Audit**:
   Verify pod health, check for crashloops, and review startup logs:
   ```bash
   kubectl get pods -n <namespace>
   kubectl logs deployment/<name> -n <namespace> --tail=50
   ```

6. **Git Commit & Push**:
   Commit the updated manifests with clear semantic messages (e.g., `chore(images): update open-webui to v0.12.0, prometheus to v3.15.0, ...`).
