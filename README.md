# platform-crds

Every CustomResourceDefinition the GlueOps platform needs, in one versioned bundle that `captain_utils` applies with
`kubectl apply --server-side --force-conflicts` **before ArgoCD and before the platform chart**. No ArgoCD Application
renders a CRD any more; this bundle is the only installer of platform CRDs.

## Profiles

Most CRDs go to every cluster. A component the platform chart deploys only on some clusters keeps its CRDs in a
*profile* — a conditional subchart — so a cluster installs only what its own values turn on.

```
kustomization.yaml              base sources          -> crds/                 (every cluster)
profiles/kubeadm/               kubeadm-only sources  -> charts/kubeadm/crds/  (kubeadm.enabled: true)
```

Consumers select with the cluster's platform values file; `captain_utils`' `crds` item does this for you:

```bash
helm template x oci://ghcr.io/glueops/platform-crds --version <v> --include-crds -f platform.yaml
```

`helm show crds` still returns the **union** of every profile, values-independent — use it to see everything the
bundle can install, and to compute the "N of M" line the apply step prints.

Every profile key is **mandatory**: `values.schema.json` marks it required and nothing defines a default, so a
renamed or missing key is a hard error (`at '/kubeadm': missing property 'enabled'`) rather than a silent fallback
to the base set. `hack/verify.sh` proves each profile is reachable, additive, disjoint from the others, and mandatory.

### Why `kubeadm` is the only profile today

It is the platform chart's right-sizing gate. `kubeadm.enabled` comes from the chart's own `values.yaml`
(`placeholder_enable_kubeadm_cluster`, filled in by terraform) and turns on Goldilocks and VPA — *"VPA is installed as
the recommender backend for Goldilocks, so it shares the single `kubeadm.enabled` right-sizing gate"*
(`templates/application-vpa.yaml`). VPA is the only component behind that gate that brings CRDs of its own, so its two
are the entire profile.

The test for whether something needs a profile: **the platform chart must already refuse to deploy it on some clusters
via a values switch.** If it does not, the CRDs ship everywhere. The bundle deliberately carries fluentd's and the ESO
generators' CRDs on clusters that run neither — profiles are for cluster *shape*, not for every unused type.

### Adding a profile

1. `profiles/<name>/kustomization.yaml` with the sources. They must not also appear in the root `kustomization.yaml`;
   `hack/verify.sh` fails on a CRD present in more than one profile.
2. `charts/<name>/Chart.yaml` — copy `charts/kubeadm/Chart.yaml` and change `name` and `description`. `hack/render.sh`
   generates `charts/<name>/crds/` but **not** this file; without it `helm package` fails inside `hack/verify.sh`.
3. `<name>` in `dependencies` in the root `Chart.yaml`, with `condition: <name>.enabled`.
4. `<name>` in `required` in `values.schema.json`.
5. `hack/render.sh && hack/verify.sh`.

The key must be one the platform chart already writes into `platform.yaml`, so nothing in captain_utils has to learn
about it. If the cluster flavour you are adding has no such key yet, add it to the platform chart first: a profile
keyed on something no values file sets fails to render (`missing property 'enabled'`), which is the designed
behaviour, not something to work around here.

## How it works

- `kustomization.yaml` is the hand-edited **source list**: one line per upstream source, pinned by tag/URL. Adding a
  CRD set is one line; bumping a version is a renovate PR.
- `glueops/` holds the **first-party** CRDs this platform defines itself, vendored rather than pinned. They are
  hand-maintained: there is no upstream to bump, so neither renovate nor `verify.sh`'s pin and completeness checks
  cover them. Keep them in step with the repo that owns the controller by hand.
- `hack/render.sh` regenerates `crds/` — one file per CRD, each starting with `---` (required: `helm show crds`
  concatenates the files without separators) — and stamps the upstream pins into `Chart.yaml` annotations
  (`glueops.dev/pin.<source>`), which the terraform module's consistency check compares against the platform chart.
- CI (`.github/workflows/ci.yaml`) re-renders and fails on drift, checks every upstream directory is fully referenced,
  rejects Gateway API / Traefik Hub / Calico CRDs, rejects duplicates, applies the bundle to a kind cluster at the fleet's
  Kubernetes version, round-trips the package through `helm show crds`, and guards against removed API versions.
- Releases (`release-please`, tag `vX.Y.Z`; the bundle stays on 0.x — a breaking change bumps the minor, a feature
  bumps the patch — until it is promoted to 1.0 deliberately) publish the chart to `oci://ghcr.io/glueops/platform-crds`, pulled by
  captain_utils through `ghcr.repo.gpkg.io`. The chart is **packaging only**: `Chart.yaml` + `crds/`; it is applied by
  captain_utils with `kubectl apply --server-side --force-conflicts` before ArgoCD and before the platform chart.
  Never `helm install` it.
- **First release only:** GitHub creates the GHCR package *private*. After the first `publish` run fails its
  "anonymously pullable" step, set https://github.com/orgs/GlueOps/packages/container/platform-crds/settings to
  **Public** and re-run the job (it deliberately checks ghcr.io before touching the mirror, which negative-caches misses).
- Keep `Chart.yaml`'s `description` under 80 characters: release-please re-serialises Chart.yaml and folds longer
  scalars, which would make the render-drift check fail on every release PR (CI enforces this).

## Operating

```
captain_utils → crds              # applies the version pinned as platform_crds_version in VERSIONS/glueops.yaml
captain_utils → argocd
captain_utils → crds              # again: recreates anything the argocd release removed (normally "no changes")
captain_utils → glueops-platform
```

- The bundle **adds and updates CRDs; it never deletes.** A CRD that upstream drops stays in the cluster until a
  human removes it (`kubectl get <kind> -A` first — deleting a CRD garbage-collects every object of that kind).
- **Fix-forward only.** A bundle older than what is live silently shrinks schemas; bump the pin, never roll it back.
- A removed API version needs a storage migration first — see [MIGRATIONS.md](MIGRATIONS.md).
- Provenance: every bundle CRD carries the label `platform.glueops.dev/bundle=platform-crds`, so the bundle's
  footprint on a cluster is one query:

  ```bash
  kubectl get crd -l platform.glueops.dev/bundle=platform-crds          # everything this bundle installed
  kubectl get crd -l '!platform.glueops.dev/bundle'                     # everything else (tenant, cloud, Calico, …)
  ```

  It is a new, GlueOps-namespaced key on purpose. It is deliberately **not** `app.kubernetes.io/managed-by`: nothing
  can be selecting on a key that did not exist, whereas taking over `managed-by` would change a key with an
  established meaning (Helm checks it when adopting a resource) to fix something cosmetic. It carries no version
  either — a value that changed per release would make every CRD diff on every bump.
  Field-manager ownership is the other half: every bundle CRD also carries `managedFields` manager
  `glueops-platform-crds` (`kubectl get crd <name> --show-managed-fields`). Orphans = CRDs with that manager, or that
  label, that are no longer in the bundle.
- **The bundle converges exactly what it declares — nothing more.** captain_utils applies and does nothing else
  (`kubectl replace` was removed: it erased `metadata.finalizers`, destroying terminating CRDs). Server-side apply
  cannot remove a field the applying manager does not set, so:

  | the bundle… | on a cluster where another installer set it |
  |---|---|
  | declares the key | our manager takes it over on the next apply — the old value is overwritten |
  | later drops a key it used to declare | removed cleanly, because we owned it |
  | never declares the key | **frozen: no bundle release can ever remove it** |

  So what upstream happens to stamp on a CRD decides what we can converge. Many CRDs here ship no labels at all;
  a cluster migrated from the old per-Application installs therefore keeps `app.kubernetes.io/managed-by: Helm` and
  `helm.sh/chart` on the CRDs whose upstream copy has no labels (measured: 8 of 83 on a real cluster — 6 KEDA, which
  is sourced from `config/crd/bases/`, plus 2 cert-manager). These are inert: nothing reads them, the set does not
  grow, and `kubectl diff` stays clean because we never apply them.

  Do **not** try to clear them by resetting ownership. `kubectl patch crd <name> --type=merge -p
  '{"metadata":{"managedFields":[{}]}}'` followed by a re-run does not work — verified: it makes the field *unowned*,
  not absent, and the next apply still does not set it, so the labels survive unchanged. It also releases claims that
  are live rather than stale. To remove one anyway, delete the key directly: `kubectl label crd <name> <key>-`.
- Flipping a profile off does not remove its CRDs. A cluster that goes `kubeadm: true → false` keeps the VPA CRDs,
  still owned by `glueops-platform-crds` but no longer in the bundle — the "orphans" case above, reached without any
  upstream change. Remove them by hand if you want them gone, after checking for live objects.

- Every bundle CRD carries `argocd.argoproj.io/sync-options: Prune=false,Delete=false` (stamped by `hack/render.sh`).
  Deleting a CRD deletes every object of that kind, so Argo CD must never prune one, even if an Application tracks it.

## OpenTelemetry CRDs

- **OpenTelemetryCollector serves only `v1beta1`.** Upstream stopped serving `v1alpha1` in operator v0.164.0, so no
  conversion webhook is needed; `hack/verify.sh` check 5b fails if a second version is ever served again. A `v1alpha1`
  collector is rejected by the API server.
- The operator chart in `GlueOps/k8s-monitoring-helm` runs with `crds.create: false`. The operator image it runs
  (`otel.manager.image.tag`) must not get ahead of `glueops.dev/pin.opentelemetry-operator`: the API server silently
  prunes fields that an older CRD does not know. Nothing in CI compares the two yet.
- The CRDs come from the operator repo (`config/crd/bases/`) because the Helm chart's copies are templates.
  `ClusterObservability` is alpha and feature-gated (the chart does not install it by default), so it is excluded in
  `hack/verify.sh`.

## Not in the bundle (by design)

- Calico / Tigera operator CRDs — installed by the `calico` Helm release (EKS) or GlueKube; the operator manages them.
- Cloud-provider CRDs (EKS VPC-CNI `vpcresources.k8s.aws`, …).
- Tenant-installed CRDs.
- Traefik Hub and Gateway API CRDs — a separate future decision; the traefik source is filtered to `traefik.io`.

The bundle is the union of CRDs any cluster flavour may need; unused CRDs on a given cluster (fluentd, the ESO
generators) are expected. VPA is not one of them — it is profile-gated, so it never reaches a cluster with
`kubeadm.enabled: false`.

## Adding or bumping a source

**Bumping** an existing source is steps 1, 3 and 4 — normally a renovate PR. On any same-repo PR the
`render-on-renovate` job re-renders and commits so the drift check passes.

1. Edit `kustomization.yaml` (a directory source must contain its own `kustomization.yaml` upstream — otherwise list
   the files individually).
2. **A new upstream repo also needs a pin.** Add `owner/repo` → pin name to `hack/pins.map`, and a matching
   `pin <name>` line to `hack/pins.sh` that parses the version out of the URL. `hack/verify.sh` fails on a repo with
   no entry — without one the source ships with no `glueops.dev/pin.<name>` annotation, and the terraform module's
   consistency check has nothing to compare against for it.
3. `hack/render.sh && hack/verify.sh` (needs kubectl, helm, yq, jq, gh). Optional on same-repo PRs — CI renders and
   commits for you; fork PRs must do it.
4. Commit `crds/` and `Chart.yaml` with the change. CI repeats the checks and applies the bundle to kind.
