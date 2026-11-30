# Orca Remote Server

Headless [Orca](https://orca.dev) runtime for the homelab cluster. The phone
runs the Orca Mobile app; this pod owns the repos, worktrees, terminals, agent
processes and sessions.

- **Deployment:** one pod, pinned to the worker, `Recreate` strategy.
- **Storage:** `orca-data` (Longhorn, 30 GiB) holds `/home/orca`: repos,
  worktrees, agent credentials, GitHub credentials and session state.
- **Access:** tailnet only, through the Tailscale Ingress at
  `wss://orca.tailcac74e.ts.net`. There is deliberately no Funnel annotation.
  The phone client is the Orca Mobile app; the server-only build does not ship
  a browser web client.
- **Image:** built from `Dockerfile` by
  `.github/workflows/orca-image.yaml` and pushed to Docker Hub as
  `danifuu/orca-server:latest`. It pins Orca 1.4.284 and OpenCode 2.4.3.

## First deploy

1. Merge this change and let Flux create the namespace, PVC and pod.
2. Keep the Docker Hub repository **public** (like `danifuu/m3uparser`);
   otherwise add an `imagePullSecret` to the pod instead.
3. Wait for the pod:

   ```bash
   kubectl -n orca get pods
   kubectl -n orca logs deploy/orca
   ```

## Pair the phone

The server runs with `--no-pairing`; create a one-time mobile offer on demand:

```bash
kubectl -n orca exec -it deploy/orca -- \
  orca-ide pair --mobile --address wss://orca.tailcac74e.ts.net
```

Scan the QR with Orca Mobile, or use `--json` and paste `result.pairingUrl`
into the app's Pair screen. The phone must be connected to the tailnet.

- The offer is reused until `--rotate` is passed.
- Treat the QR/pairing URL like a password; it grants access to this runtime.
- If an old offer is stuck, rerun with `--rotate`.
- Existing paired phones keep access across pod restarts and do not need the
  pairing command again.
- Use `--address wss://...`, not just the hostname: without the scheme the CLI
  advertises `ws://host:6768`, which the Tailscale Ingress does not serve.

## Sign in OpenCode (DeepSeek)

Run this inside the pod. It opens OpenCode's provider picker; choose
**DeepSeek** and paste the DeepSeek API key:

```bash
kubectl -n orca exec -it deploy/orca -- orca-ide account add --agent opencode
```

This is a one-time bootstrap and needs a terminal with `kubectl` access; after
that, pairing and day-to-day agent work are phone-only. Orca stores the
OpenCode credential on the PVC. OpenCode is baked into the image; add Claude
Code, Codex or another CLI later by extending the Dockerfile.

## GitHub access and the first repo

`gh` is installed in the image. Device-flow login and clone:

```bash
kubectl -n orca exec -it deploy/orca -- gh auth login
kubectl -n orca exec -it deploy/orca -- gh auth setup-git
kubectl -n orca exec -it deploy/orca -- \
  git clone https://github.com/danifuuu/homelab.git /home/orca/repos/homelab
kubectl -n orca exec -it deploy/orca -- \
  orca-ide repo add --path /home/orca/repos/homelab
```

After that, create worktrees and start agents from the mobile app. The usual
checks still apply; install any project-specific toolchain (Go, Helm, etc.) by
extending the image rather than installing into the running pod.

## Cluster access (read-only)

The pod has a dedicated `orca` ServiceAccount and an in-cluster kubeconfig at
`/etc/orca/config` (`KUBECONFIG` is already set). The kubeconfig uses the pod's
projected service-account token via `tokenFile`, so the token is short-lived
and rotated by Kubernetes; there is no static cluster credential in Git or on
the PVC.

Installed for the agent:

- `kubectl` (matches the cluster's v1.35 line)
- `flux`
- `kustomize`

Allowed: `kubectl get/describe/logs/top/events`, `flux get`, `kustomize build`,
and read access to Flux, Longhorn, monitoring, cert-manager,
external-secrets, Gateway API and Tailscale CRDs. The context namespace is
`orca`; use `-A` or `-n` explicitly.

Not allowed by design: reading Secrets, `pods/exec`, `pods/attach`,
`pods/portforward`, and every write verb. `helm list` will not work because
Helm stores releases in Secrets; use `flux get helmreleases -A` instead.
Read access still includes ConfigMaps and pod logs, which can contain sensitive
values; treat them as private.

Verify from the pod:

```bash
kubectl -n orca exec deploy/orca -- kubectl get nodes
kubectl -n orca exec deploy/orca -- kubectl auth can-i --list
kubectl -n orca exec deploy/orca -- flux get kustomizations -A
kubectl -n orca exec deploy/orca -- kustomize build /home/orca/orca/projects/homelab/k8s >/dev/null
```

Changes still go through Git and Flux. Do not add a cluster-admin kubeconfig
or `cluster-admin` binding to the pod. `talosctl`/`talosconfig` are deliberately
not provided; Talos has no RBAC and node-level access should stay on a trusted
workstation.

## Updating

The deployment uses `:latest` with `imagePullPolicy: Always`, but Kubernetes
does not restart a pod just because a tag moved. After the image workflow
finishes:

```bash
kubectl -n orca rollout restart deploy/orca
```

Bump these in `Dockerfile` when needed:

- `ORCA_VERSION` — keep it compatible with the installed mobile app.
- `OPENCODE_VERSION` — OpenCode CLI version (currently the OpenCode 2 line).

## Operational notes

- **A pod restart is a reboot.** Running agents and terminals are killed; the
  PVC and paired devices survive. There is intentionally no liveness probe, so
  a transient issue does not silently kill work. Use `Recreate`, not RollingUpdate.
- **Sizing:** idle Orca is ~600 MiB; the 4 GiB limit is for agents. Raise the
  limit/request if you run several agents in parallel.
- **Storage performance:** Longhorn is HDD-backed here, so large `git status`,
  `npm install` and build steps are slow. The 30 GiB volume can be expanded.
- **Backups:** this volume contains OpenCode/API and GitHub credentials.
  Longhorn snapshots/backups are not configured by this repo; losing the PVC
  means re-authenticating the agents and re-cloning repos. Longhorn volumes are
  not encrypted at rest by default.
- **Do not expose it publicly.** The Orca docs require a private network path
  (tailnet, WireGuard, SSH forward or authenticated tunnel). Do not add
  `tailscale.com/funnel: "true"`.
- **It is not a desktop.** Terminals, chat, worktrees, diffs and source control
  work from mobile. Orca's embedded browser/Design Mode and computer-use
  features expect a desktop session and are not available in this container.
- **Changing the hostname:** update `tls.hosts` in `tailscale-ingress.yaml` and
  the `--pairing-address` argument in `deployment.yaml` together.
