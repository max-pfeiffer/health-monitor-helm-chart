# CLAUDE.md

Instructions for Claude when working on this repository. This file holds the rules and decisions. The reference
material is in `docs/`: read the matching file **before** working on that area.

| Working on… | Read first |
|---|---|
| Deployments, env vars, URLs, database, Keycloak, migrations | [`docs/applications.md`](docs/applications.md) |
| HTTPRoutes, Ingress, network policies | [`docs/networking.md`](docs/networking.md) |
| CI, release-please, publishing, signing, Renovate, validation, e2e tests | [`docs/release.md`](docs/release.md) |

## Purpose and scope

A Helm chart (`health-monitor`) that installs the Health Monitor applications:

* [Health Monitor Backend](https://github.com/max-pfeiffer/health-monitor-backend): the REST API (FastAPI)
* [Health Monitor Frontend](https://github.com/max-pfeiffer/health-monitor-frontend): the web UI (a single-page app
  served by nginx). It uses the backend's REST API **from the browser**.

**Out of scope:** the PostgreSQL database (run by CloudNativePG), Keycloak, the Gateway, the CNPG operator and Cilium.
They are prerequisites. The chart consumes them and never creates, modifies or deletes them.

## Target environment

| Component | Version / product |
|---|---|
| Gateway API | **v1.6.3** CRDs (standard channel), `HTTPRoute` `gateway.networking.k8s.io/v1` |
| Kubernetes | **≥ 1.33** (Cilium 1.20 is e2e-tested on 1.33–1.36) |
| CNI and Gateway implementation | **Cilium ≥ 1.20.3** (Cilium Gateway API; 1.20 requires Gateway API ≥ v1.6.1, and 1.20.3 moved its conformance dependency to v1.6.3) |
| GitOps | **Argo CD** |
| Database | PostgreSQL run by **CloudNativePG**, managed outside the chart |
| Identity provider | **Keycloak**, running in the same cluster **behind the same Gateway** |
| Chart distribution | **OCI chart on GHCR** (`oci://ghcr.io/max-pfeiffer/charts/health-monitor`), released with **release-please** |

## Architecture

```
            ┌──► Frontend pods (static files: SPA, /config.json)
Browser ──► Cilium Gateway
            ├──► Backend pods (REST API /api/v1) ──► PostgreSQL (external, CNPG)
            └──► Keycloak (external)                    ▲
                     ▲                                  └── Migrations Job (pre-install/pre-upgrade, PreSync)
Backend pods ────────┘ internal Service URL (JWKS fetch), not through the Gateway
```

* The browser loads the frontend and then calls the backend and Keycloak **directly** through the Gateway. The
  frontend pods make no outgoing connections at all.
* The backend fetches Keycloak's JWKS **server-side** through Keycloak's **cluster-internal Service**
  (`keycloak.backendUrl`), never through the public Gateway URL (see `docs/networking.md`).

## Repository layout

```
charts/health-monitor/        # the chart
  Chart.yaml  values.yaml  values.schema.json  README.md (helm-docs)  NOTES.txt
  ci/                         # values files for ct lint and validation
  templates/  templates/tests/
  tests/                      # helm-unittest suites
docs/                         # reference for Claude and maintainers
hack/e2e/                     # kind + Cilium end-to-end setup
.github/workflows/            # ci.yml, release.yml
ct.yaml  renovate.json  release-please-config.json  .release-please-manifest.json
README.md                     # prerequisites, installation, Argo CD example, operations
```

## Core rules

### Applications and configuration
* Take environment variables, ports, probes and commands from `docs/applications.md`. Do not invent settings. When
  bumping an image tag, check the app repository for new or changed settings and update `docs/applications.md`.
* Derive the public URLs and the cross-application settings (`VITE_API_BASE_URL`, `CORS_ALLOWED_ORIGINS`, Keycloak
  URL/realm) in **one place in `_helpers.tpl`**.
* Secrets are only ever referenced (`existingSecret`), never rendered or stored in values.

### Horizontal scaling
* Both apps are stateless and must run with multiple replicas. Per component: `replicaCount`, an optional HPA
  (`autoscaling/v2`), an optional PDB that never blocks drains with a single replica, and soft
  `topologySpreadConstraints`.
* Do not render `spec.replicas` when the HPA is enabled, or Argo CD and the HPA fight over it.
* Zero-downtime rollouts: a rolling update with `maxUnavailable: 0`, readiness probes, and a native
  `lifecycle.preStop.sleep` (beta and enabled by default since Kubernetes 1.30) so the Gateway stops routing before the pod shuts down. Do not run
  `sleep` commands in the containers.
* Always set resource requests, because the HPA needs them.
* **Database connection budget:** each backend replica can open up to **15** connections (SQLAlchemy pool 5 +
  overflow 10; the app does not make this configurable). The templates must `fail` if
  `(max replicas + 1 migrations Job) × 15 > database.maxConnections − database.reservedConnections`. Max replicas means
  `autoscaling.maxReplicas` when the HPA is on, else `replicaCount`.

### Database migrations
* Migrations run once per release in a dedicated Job, **before** the backend is updated: Helm
  `pre-install,pre-upgrade`, and Argo CD `PreSync`. Never run them in an init container or in every replica.
* **Old backend pods keep serving during and after the migration**, so every migration must stay compatible with
  the previous backend version (expand/contract). When bumping the backend tag, check its new Alembic revisions. If a
  migration is destructive, flag it as a breaking change (`feat!:`) and document the upgrade path.
* `helm rollback` and Argo CD rollbacks do **not** downgrade the schema. Only the documented manual rollback
  (`migrations.rollback.*`) does.
* Details: `docs/applications.md#database-migrations`.

### Argo CD compatibility
* Rendering must be **deterministic**: no `lookup`, no `randAlphaNum`/`uuidv4`/`now`, no generated secrets or
  certificates.
* No `.Capabilities.APIVersions` checks for CRDs: they break `helm lint`/`helm template` without a cluster. Document
  the CRDs as prerequisites instead.
* Hooks carry both the Helm and the Argo CD annotations. Argo CD runs `PreSync` hooks on **every** sync.
* Argo CD does not run Helm test hooks. Tests are for `helm test` in CI and manual installs.
* The README contains an example Argo CD `Application` (OCI source `ghcr.io/max-pfeiffer/charts`, chart
  `health-monitor`).

### Security
* Restricted Pod Security Standard: `runAsNonRoot`, an **explicit numeric `runAsUser`/`runAsGroup`**,
  `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `seccompProfile.type: RuntimeDefault`.
  * The frontend image declares `USER nginx` (a name, not a number), so the kubelet cannot verify that it is
    non-root and refuses to start it. **Always set `runAsUser: 101`, `runAsGroup: 101`** for the frontend.
  * Backend: `runAsUser: 1000`, `runAsGroup: 1000`.
* `readOnlyRootFilesystem: true` for the backend (with an `emptyDir` at `/tmp`). `false` for the frontend: its
  entrypoint writes `config.json`.
* One ServiceAccount per component, with `automountServiceAccountToken: false`. Neither app uses the Kubernetes API.
* Network policies are on by default. Default-deny is rendered **explicitly**; never rely on empty rules, whose
  meaning differs between Cilium and Kubernetes (see `docs/networking.md`).

### Chart conventions
* `Chart.yaml`: `apiVersion: v2`, `type: application`, name `health-monitor`, no dependencies.
  `kubeVersion: ">=1.33.0-0"`: the oldest version Cilium 1.20 is tested on. Gateway API supports the 5 most recent
  minor versions, and `preStop.sleep` exists since 1.30. Raise it when the supported Cilium version drops 1.33.
* **Do not bump the chart `version` by hand.** release-please does it from Conventional Commits.
* **Image tags** are pinned per component (`backend.image.tag`, `frontend.image.tag`). Never `latest`, never derived
  from `appVersion`. `appVersion` mirrors the backend tag, for display only. Renovate updates the tags.
* Images: `image.registry` (default `docker.io`), `image.repository`, `image.tag`, `image.digest` (optional) and
  `image.pullPolicy`, plus `global.imageRegistry` to override all registries (Docker Hub rate limits, mirrors).
* Values groups: `global`, `backend`, `frontend`, `migrations`, `database`, `keycloak`, `networkPolicy`.
* Each app component has: `replicaCount`, `image`, `imagePullSecrets`, `resources`, `podSecurityContext`,
  `securityContext`, `serviceAccount`, `service`, `httpRoute`, `ingress`, `autoscaling`, `podDisruptionBudget`,
  `networkPolicy` (extras only), `nodeSelector`, `tolerations`, `affinity`, `topologySpreadConstraints`,
  `priorityClassName`, `revisionHistoryLimit`, `extraEnv`, `podAnnotations`, `podLabels`, probes.
* Required values (`database.existingSecret`, `keycloak.url`, `keycloak.backendUrl`, a hostname or `publicUrl` per
  exposed component) are enforced with `required` in the templates **and** in `values.schema.json`.
* `values.schema.json` uses `additionalProperties: false` for all chart-defined objects, so typos fail fast. It stays
  open (`true`) only for Kubernetes pass-through fields: `resources`, `affinity`, `tolerations`, `nodeSelector`,
  `topologySpreadConstraints`, `podAnnotations`, `podLabels`, `extraEnv`, `extraIngress`, `extraEgress`,
  security contexts and route `filters`/`rules`.
* Labels: the recommended `app.kubernetes.io/*` labels plus `app.kubernetes.io/component` (`backend`, `frontend`,
  `migrations`, `test`), defined in `_helpers.tpl`.
* Document values with helm-docs comments (`# --`), and regenerate the chart README.
* `NOTES.txt`: the public URLs, the Keycloak client settings to configure, the Gateway `allowedRoutes` requirement, and
  how to check the migrations Job (`kubectl logs job/...`, kept for `ttlSecondsAfterFinished`).

## Validation (quick)

```shell
CHART=charts/health-monitor
helm lint $CHART -f $CHART/ci/default-values.yaml
helm template test $CHART -f $CHART/ci/default-values.yaml > /dev/null
helm unittest $CHART
```

Run the full matrix, kubeconform and the e2e tests as described in `docs/release.md#validation` before considering a
change done.

## Git

* Commit or push only when asked. Commits follow [Conventional Commits](https://www.conventionalcommits.org/) because
  release-please derives versions from them. Changing or removing a value is breaking (`feat!:`).
* Never commit secrets, real credentials or Keycloak client secrets.
