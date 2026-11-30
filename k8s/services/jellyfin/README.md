# Jellyfin (disabled)

Jellyfin was disabled on 2026-11-30. The manifests are intentionally kept in
this directory, but the Flux `Kustomization` that applied them is commented out
in `k8s/services-kustomizations/flux-releases.yaml`, so nothing here is
reconciled anymore.

Because that Kustomization used `prune: true`, disabling it also deleted the
`jellyfin` namespace, the Helm release and the `jellyfin-config` /
`jellyfin-media` Longhorn volumes.

Related pieces that were disabled with it:

- `jellyfin-secret` `ExternalSecret` (commented out in
  `k8s/infrastructure/external-secrets/resources/externalsecrets.yaml`)
- the `jellyfin` Grafana dashboard generator (commented out in
  `k8s/infrastructure/monitoring/resources/kustomization.yaml`; the JSON file
  was kept)

## Re-enabling

1. Uncomment the `jellyfin-operators` Kustomization in
   `k8s/services-kustomizations/flux-releases.yaml`.
2. Uncomment the `jellyfin-secret` `ExternalSecret` and the
   `jellyfin-grafana-dashboard` generator.
3. Make sure the `jellyfin/*` keys still exist in the Bitwarden project.
4. Commit to `main` and let Flux reconcile. The PVCs start empty, so the
   m3uparser CronJob rebuilds the `.strm` catalog and Jellyfin needs its
   initial setup again.

The Intel GPU device plugin (`k8s/infrastructure/intel-device-plugin/`) was
left enabled; `values.yaml` still requests `gpu.intel.com/i915` for hardware
transcoding.
