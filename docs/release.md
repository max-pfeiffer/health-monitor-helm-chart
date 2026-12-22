# Release, CI and validation reference

## Versioning
* Conventional Commits drive the versioning: `fix:` → patch, `feat:` → minor, `feat!:`/`BREAKING CHANGE:` → major.
  Changing or removing a value is breaking.
* **Never bump `Chart.yaml` `version` by hand.** release-please does it.
* The initial `.release-please-manifest.json` version and `Chart.yaml` `version` must match (e.g. `0.1.0`).

## release-please
* `release-please-config.json`:
  ```json
  {
    "packages": {
      "charts/health-monitor": { "release-type": "helm", "package-name": "health-monitor" }
    }
  }
  ```
  Tags look like `health-monitor-v<version>`. release-please updates `Chart.yaml` `version` and
  `charts/health-monitor/CHANGELOG.md`.
* `.release-please-manifest.json`: `{ "charts/health-monitor": "0.1.0" }`
* PRs that release-please creates with `GITHUB_TOKEN` do **not** trigger other workflows. If CI must run on release
  PRs, use a GitHub App token for release-please.

## Release workflow (`.github/workflows/release.yml`, on push to `main`)
1. `googleapis/release-please-action@v4` (id `release`), pinned to a commit SHA.
2. Only when a release was created. The chart is a **path package**, so the outputs are prefixed with the path
   (README, "Path outputs"): `charts/health-monitor--release_created`, `charts/health-monitor--version` and
   `charts/health-monitor--tag_name`. The path contains `/`, so use bracket access:
   `if: ${{ steps.release.outputs['charts/health-monitor--release_created'] }}`. Plain `release_created` is only set
   for a package at the repository root (`.`).
3. `helm package charts/health-monitor`
4. `helm registry login ghcr.io -u ${{ github.actor }} --password-stdin` (with `GITHUB_TOKEN`)
5. `helm push health-monitor-<version>.tgz oci://ghcr.io/max-pfeiffer/charts`, and capture the digest from the output.
6. **Sign** keyless with cosign (GitHub OIDC): `cosign sign --yes ghcr.io/max-pfeiffer/charts/health-monitor@<digest>`
* Permissions: `contents: write`, `pull-requests: write`, `packages: write`, `id-token: write`.
* The GHCR package must be made public once, manually, after the first push.
* Pin actions to commit SHAs. Renovate keeps them up to date.
* Document verification in the README:
  `cosign verify ghcr.io/max-pfeiffer/charts/health-monitor:<version> --certificate-identity-regexp 'https://github.com/max-pfeiffer/health-monitor-helm-chart/.*' --certificate-oidc-issuer https://token.actions.githubusercontent.com`.
  Optionally enforce it with Kyverno.

## Renovate (`renovate.json`)
* `helm-values` manager for `charts/health-monitor/values.yaml` (`backend.image`, `frontend.image`), plus GitHub
  Actions.
* `semanticCommits: "enabled"`. Image updates: `fix(deps):` for patch, `feat(deps):` for minor and major, so
  release-please releases the chart.
* When Renovate bumps the **backend** tag, also update `appVersion`, and review the new Alembic migrations for
  expand/contract compatibility (see CLAUDE.md).

## CI workflow (`.github/workflows/ci.yml`, on PRs)
* `ct lint` with `ct.yaml`:
  ```yaml
  chart-dirs: [charts]
  target-branch: main
  check-version-increment: false   # release-please bumps versions
  validate-maintainers: false
  ```
  `ct` picks up `charts/health-monitor/ci/*-values.yaml`.
* `helm unittest charts/health-monitor`
* `kubeconform -strict` on the rendered manifests, with the Kubernetes schemas plus CRD schemas for Gateway API
  v1.6.3 and Cilium (e.g. from the datreeio CRDs-catalog)
* `helm-docs` and `git diff --exit-code`, so a stale chart README fails the build

## Validation

The required values make plain `helm lint`/`helm template` fail. Always pass a CI values file.

```shell
CHART=charts/health-monitor
V="-f $CHART/ci/default-values.yaml"
helm lint $CHART $V
helm template test $CHART $V > /dev/null
helm template test $CHART $V --set networkPolicy.flavor=kubernetes
helm template test $CHART $V --set networkPolicy.enabled=false
helm template test $CHART $V --set backend.autoscaling.enabled=true --set frontend.autoscaling.enabled=true
helm template test $CHART -f $CHART/ci/ingress-values.yaml
helm unittest $CHART
```

Negative checks, covered in `helm unittest`:
* A missing required value fails with a helpful message.
* `httpRoute` and `ingress` both enabled for one component fails.
* Exceeding the connection budget fails.
* The deny-all is asserted for each component and each flavor.
* The frontend has `runAsUser: 101`.

## End-to-end testing (`hack/e2e/`)
Run it for changes to routing, network policies or migrations:

* **kind** without its default CNI and without kube-proxy, plus **Cilium** (`kubeProxyReplacement: true`,
  `gatewayAPI.enabled: true`, Hubble enabled).
* The Cilium Gateway needs a LoadBalancer address in kind: LB IPAM (a `CiliumLoadBalancerIPPool` from the kind Docker
  network) with `l2announcements.enabled: true`, or `gatewayAPI.hostNetwork.enabled: true`.
* Gateway API v1.6.3 CRDs, installed **before** Cilium, and a test `Gateway`.
* The CNPG operator and a test `Cluster`, as fixtures only.
* Keycloak, behind the test Gateway, with the realm from the app repos (`compose/keycloak/realm.json`). Its redirect
  URIs and web origins are **localhost-only**, so patch them to the test hostname.
* Checks: login in the browser works, API calls succeed, the migrations Job completes, `helm test` passes, a scale-up
  to the HPA max stays within the connection budget, and `hubble observe --verdict DROPPED` shows only the expected
  drops (e.g. a frontend egress attempt).
