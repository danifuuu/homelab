# AGENTS.md

GitOps homelab: a bare-metal Talos Kubernetes cluster fully managed by Flux CD. Git (`main` branch) is the source of truth — there is no local `kubectl apply`/`helm install`; changes take effect only by committing to `main` and letting Flux reconcile.

## Workflow: every change goes through a PR

Never commit or push directly to `main`, not even for a one-line fix, a values tweak or a docs change. Always: branch off `main` → commit → push the branch → open a PR (`gh pr create`) → review → merge. Flux only reconciles after the merge.

## Layout

- `k8s/` — Flux GitOps root. `k8s/flux-system/gotk-sync.yaml` sets the Flux `path: ./k8s`. Each component dir holds its release-stage manifests (`namespace.yaml`, `repository.yaml`, `release.yaml`) plus a `resources/` subdir for custom resources.
- `opentofu/` — one-time Flux bootstrap (github + flux providers). Not used after initial setup.
- `talos/` — Talos node config; holds `talosconfig`/`kubeconfig` (gitignored) plus a README.
- `telegram/` — standalone Go service (Telegram notification bot), separate module from the rest of the repo.
- `.github/scripts/flux-diff/` — Go CLI used by CI to render Helm diffs on PRs.

## Flux wiring (easy to get wrong)

The real entrypoint is `k8s/kustomization.yaml`. It references these Kustomizations:

- `k8s/infra-kustomizations/flux-releases.yaml` — stage 1 (namespaces/HelmReleases/CRDs), every entry has `wait: true`
- `k8s/infra-kustomizations/flux-resources.yaml` — stage 2 (custom resources, `dependsOn` stage 1)
- `k8s/services-kustomizations/flux-releases.yaml` — services (telegram-bot, opengym, orca; jellyfin disabled)

To add a component: create `k8s/infrastructure/<name>/` with its release manifests, add a `resources/` subdir if it creates custom resources, then register a release-stage `Kustomization` in `flux-releases.yaml` (and a `dependsOn` resources-stage entry in `flux-resources.yaml` when needed).

`wait: true` on stage 1 is required for `dependsOn` to gate on HelmRelease/CRD readiness (without it, `dependsOn` only waits for manifests to be applied).

Current service state: jellyfin is **disabled** (manifests kept in `k8s/services/jellyfin/`, Flux Kustomization commented out in `flux-releases.yaml`); telegram-bot, opengym and orca are **enabled**; `project-zomboid` has been removed.

`k8s/flux-system/gotk-sync.yaml` and `gotk-components.yaml` are Flux-generated — don't hand-edit them; re-run bootstrap if needed.

**Merging a Flux bump does not upgrade the controllers.** The root `k8s/kustomization.yaml` does not include `k8s/flux-system/`, so `gotk-components.yaml` is only applied at bootstrap: the file in Git is the desired-version record, not a reconciled object. After merging the Renovate PR (or any change to that file), apply it to the cluster by hand:

```bash
version=$(sed -n 's/^# Flux Version: v//p' k8s/flux-system/gotk-components.yaml)
flux install --version="v$version"    # same manifest bootstrap applies
kubectl -n flux-system get deploy      # images should match the file
```

The local `flux` CLI must be at least the target version (it refuses to install a newer minor); fetch the matching release binary if it lags. Renovate repeats this reminder in the body of Flux bump PRs.

## Secrets

Secrets are delivered by **External Secrets Operator** (`k8s/infrastructure/external-secrets/`) backed by **Bitwarden Secrets Manager**. `k8s/infrastructure/external-secrets/resources/` defines the `ClusterSecretStore bitwarden` and the `ExternalSecret`s for AdGuard, the Telegram bot and Grafana. The Jellyfin `ExternalSecret` is kept commented out while the service is disabled.

- Set up in Bitwarden: one secret per key, named `<namespace>/<KEY>` (see `resources/externalsecrets.yaml` for the full list), plus the org/project IDs in `resources/clustersecretstore.yaml`.
- **One manual bootstrap** (not GitOps-managed): the Bitwarden machine-account token Secret `external-secrets/bitwarden-access-token` (key `token`).
- Legacy `*.secret.yaml` files are gitignored and no longer consumed; the remaining ones exist locally only.

## TLS

`cert-manager` issues a self-signed bootstrap issuer → internal CA (`ClusterIssuer homelab-ca`) → wildcard `*.homelab.home.arpa` cert used by the `homelab-gateway` HTTPS listener. The Bitwarden SDK server also gets a cert from `homelab-ca`; Stakater Reloader (scoped to `external-secrets`) rolls the SDK server pod when `bitwarden-tls-certs` is renewed, since it only reads its cert files at startup.

## Commands

```bash
# Cluster access (or `direnv allow`; .envrc is gitignored)
export TALOSCONFIG=talos/talosconfig
export KUBECONFIG=talos/kubeconfig

# Flux bootstrap (one-time; needs opentofu/terraform.tfvars — gitignored)
cd opentofu && tofu init && tofu apply

# Flux status / force reconcile
flux get kustomization
flux reconcile kustomization flux-system --with-source

# Validate manifests locally
kustomize build k8s

# Go modules (two separate modules)
go build ./...          # in telegram/
go build ./...          # in .github/scripts/flux-diff/
```

There is no test suite or lint/typecheck config in this repo.

## Orca worker cluster access

When running inside the Orca server pod (`k8s/services/orca`), `KUBECONFIG` is set to a read-only in-cluster kubeconfig for the `orca` ServiceAccount. `kubectl`, `flux` and `kustomize` are installed.

- Allowed: `kubectl get/describe/logs/top/events`, `flux get`, `kustomize build`.
- Use `-A` or `-n` explicitly; the default context namespace is `orca`.
- Not allowed: Secrets, `pods/exec`, `pods/attach`, `pods/portforward`, and every write verb. `helm list` needs Secrets; use `flux get helmreleases -A` instead.
- ConfigMaps and pod logs are readable and may contain sensitive values; treat them as private.
- Changes are GitOps only: commit/push and let Flux reconcile. Do not attempt `kubectl apply/delete`.
- `talosctl` is not available in the pod; node-level work stays on a trusted workstation.

## CI

`.github/workflows/flux-diff.yaml` runs on PRs touching `k8s/**`. It builds the Go `flux-diff` tool (`.github/scripts/flux-diff/main.go`) and posts a rendered Helm manifest diff as a PR comment. The tool shells out to `helm` and `diff` and resolves `HelmRelease` values from inline `spec.values` plus `valuesFrom` ConfigMap files. The compiled binary is gitignored (`.github/scripts/flux-diff/flux-diff`).

## Renovate

`renovate.json` disables docker image bumps inside `k8s/flux-system/gotk-components.yaml` (Flux manages those holistically) and scopes flux/kubernetes managers to `k8s/**`.

## Telegram bot

Go 1.26 module (`github.com/dani/homelab/telegram`), built `CGO_ENABLED=0` into a `scratch` image, published as `danifuu/telegram-bot:latest`. Runtime env: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` (required), `WEBHOOK_SECRET` (optional). Exposes `POST /notify` and `GET /healthz`. Deployed by `k8s/services/telegram-bot/deployment.yaml` with `envFrom` secret `telegram-bot-secret`.

## Network context

Cluster nodes `192.168.1.5` (control plane) and `192.168.1.6` (worker); services are published under `*.home.arpa` via ExternalDNS → AdGuard Home (Raspberry Pi, `192.168.1.2`). GitHub org is `danifuuu`.
