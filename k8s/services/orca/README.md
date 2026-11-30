# Orca Remote Server

Headless [Orca](https://orca.dev) runtime for the homelab cluster. The phone
runs the Orca Mobile app; this pod owns the repos, worktrees, terminals, agent
processes and sessions.

- **Deployment:** one pod, pinned to the worker, `Recreate` strategy.
- **Storage:** `orca-data` (Longhorn, 30 GiB) holds `/home/orca`: repos,
  worktrees, agent OAuth credentials, GitHub credentials and session state.
- **Access:** tailnet only, through the Tailscale Ingress at
  `wss://orca.tailcac74e.ts.net`. There is deliberately no Funnel annotation.
  The phone client is the Orca Mobile app; the server-only build does not ship
  a browser web client.
- **Image:** built from `Dockerfile` by
  `.github/workflows/orca-image.yaml` and pushed to
  `ghcr.io/danifuuu/orca-server:latest`.

## First deploy

1. Merge this change and let Flux create the namespace, PVC and pod.
2. Make the GHCR package public once: GitHub → your profile/org → **Packages**
   → `orca-server` → **Package settings** → **Change visibility** → **Public**.
   If you prefer to keep it private, add an `imagePullSecret` to the pod
   instead.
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

## Sign in the agent accounts (OAuth)

Run these inside the pod, one at a time. They print a URL/device code that can
be completed on the phone:

```bash
kubectl -n orca exec -it deploy/orca -- orca-ide account add --agent claude
kubectl -n orca exec -it deploy/orca -- orca-ide account add --agent codex
```

This is a one-time bootstrap and needs a terminal with `kubectl` access; after
that, pairing and day-to-day agent work are phone-only. Orca stores the
accounts on the PVC. `Claude Code` and `Codex` are baked into the image; add
OpenCode later by extending the Dockerfile.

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

## Updating

The deployment uses `:latest` with `imagePullPolicy: Always`, but Kubernetes
does not restart a pod just because a tag moved. After the image workflow
finishes:

```bash
kubectl -n orca rollout restart deploy/orca
```

Bump these in `Dockerfile` when needed:

- `ORCA_VERSION` — keep it compatible with the installed mobile app.
- `CLAUDE_CODE_VERSION` / `CODEX_VERSION` — agent CLI versions.

## Operational notes

- **A pod restart is a reboot.** Running agents and terminals are killed; the
  PVC and paired devices survive. There is intentionally no liveness probe, so
  a transient issue does not silently kill work. Use `Recreate`, not RollingUpdate.
- **Sizing:** idle Orca is ~600 MiB; the 4 GiB limit is for agents. Raise the
  limit/request if you run several agents in parallel.
- **Storage performance:** Longhorn is HDD-backed here, so large `git status`,
  `npm install` and build steps are slow. The 30 GiB volume can be expanded.
- **Backups:** this volume contains OAuth tokens and GitHub credentials.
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
