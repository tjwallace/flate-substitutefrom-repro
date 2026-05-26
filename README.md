# flate changed-only substituteFrom producer repro

Minimal Flux repository reproducing a flate changed-only regression where a HelmRelease-only change promotes a parent Kustomization that needs a `postBuild.substituteFrom` ConfigMap rendered by an unchanged sibling Kustomization.

## Graph

```text
Kustomization/flux-system/cluster-apps
  spec.path: ./kubernetes/apps
  spec.postBuild.substituteFrom:
    - kind: ConfigMap
      name: cluster-settings

Kustomization/flux-system/cluster-vars
  spec.path: ./kubernetes/flux/vars
  renders ConfigMap/flux-system/cluster-settings

Kustomization/communication/ntfy
  nested under ./kubernetes/apps/communication/ntfy
  contains the changed HelmRelease
```

## Reproduction

This repository has two commits:

1. `baseline manifests`
2. `change helmrelease annotation`

Run changed-only mode against the previous commit:

```bash
flate test kustomization --path ./kubernetes --base HEAD~1
```

Affected versions fail with:

```text
Kustomization/flux-system/cluster-apps FAILED (dependencies failed: ConfigMap/flux-system/cluster-settings: dependency not found)
```

Expected behavior: `cluster-vars` is retained/materialized as the producer of `cluster-settings`, and all three Kustomizations pass.
