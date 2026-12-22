# CLAUDE.md

Instructions for Claude when working on this repository.

## Purpose

This repository contains a Helm chart that installs the **Health Monitor** application stack on Kubernetes:

* [Health Monitor Backend](https://github.com/max-pfeiffer/health-monitor-backend): provides the REST API
* [Health Monitor Frontend](https://github.com/max-pfeiffer/health-monitor-frontend): the web UI, which uses the backend's REST API

## Architecture

```
            ┌──► Frontend (static files: SPA, /config.json)
Browser ──► Gateway
   │        └──► Backend (REST API) ──► PostgreSQL (CloudNativePG cluster)
   │                    │
   └──► Keycloak ◄──────┘   (OIDC authentication / JWKS)
```

The browser loads the frontend's static files and then calls the backend REST API and Keycloak **directly**. The
frontend pods never talk to the backend or to Keycloak.

### Backend
* A Python FastAPI app (uvicorn, one process per container), with SQLModel/SQLAlchemy, psycopg2 and Alembic.
  Image: `pfeiffermax/health-monitor-backend`, runs as uid 1000. Container port **8000**.
* The image entrypoint **requires a command argument**. Without one it exits with code 104:
  * `args: ["health-monitor-backend"]` starts the API server (the `Deployment`).
  * `args: ["database-migrations"]` runs `alembic upgrade head` followed by `alembic check` (the migrations `Job`).
* Endpoints:
  * REST API under **`/api/v1/...`**
  * `/healthz`: liveness, no dependencies. Use it for the `livenessProbe`.
  * `/readyz`: readiness, runs `SELECT 1` against the database. Use it for the `readinessProbe`.
  * `/docs` (Swagger UI); `/` redirects to `/docs`
* Deployed as a `Deployment` with a `Service`, and exposed through an `HTTPRoute` (or optionally an `Ingress`) on the
  path prefix `/api`, with no path rewrite. See [Exposing the applications](#exposing-the-applications-gateway-api).
* Uses a PostgreSQL database. **The chart does not run PostgreSQL itself**: it is run and configured by
  [CloudNativePG (CNPG)](https://cloudnative-pg.io/).
* Validates the access tokens that Keycloak issues (RS256 JWTs, user = `sub` claim). It fetches the JWKS **server-side**
  from Keycloak and caches it for 15 minutes.
* matplotlib writes to `MPLCONFIGDIR=/tmp/matplotlib`. To use `readOnlyRootFilesystem: true`, mount an `emptyDir` at
  `/tmp`.

#### Backend environment variables

| Variable | Default in app | Chart behaviour |
|---|---|---|
| `DATABASE_URL` | `postgresql+psycopg2://postgres:postgres@localhost:5432/health_monitor` | **Always set by the chart from a Secret** (`secretKeyRef`). With CNPG, use the `uri` key of `<cluster-name>-app` (`postgresql://…`: SQLAlchemy defaults to psycopg2). With an external DB, use an `existingSecret` plus key. |
| `KEYCLOAK_URL` | `http://localhost:8080` | **Required.** Base URL that the backend pod uses to fetch `${KEYCLOAK_URL}/realms/${KEYCLOAK_REALM}/protocol/openid-connect/certs`. It may be a cluster-internal URL, because the backend does not verify the issuer. Default: the public Keycloak URL that the frontend uses, overridable separately. |
| `KEYCLOAK_REALM` | `health-monitor` | Shared `keycloak.realm` value, used for both the frontend and the backend. |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | Comma-separated origins. **Always set it**, or the default (localhost) breaks production. Default: the frontend's origin(s) from its route hostnames (`https://<hostname>`). Extra origins are configurable. |
| `KEYCLOAK_JWKS_JSON` | unset | Inline JWKS that bypasses Keycloak. **For tests only**: do not expose it in `values.yaml`. |

Migrations `Job` only:

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Same Secret as the backend |
| `DATABASE_ALEMBIC_MIGRATION_ROLLBACK` | `"true"` runs `alembic downgrade $DATABASE_ALEMBIC_MIGRATION_REVISION` instead of upgrading. Default `"false"`. Expose it as an explicit, documented manual operation only. |
| `DATABASE_ALEMBIC_MIGRATION_REVISION` | Target revision for a rollback |

### Frontend
* A Vue 3 single-page app / PWA served as static files by unprivileged nginx (`nginxinc/nginx-unprivileged`, uid 101).
  Image: `pfeiffermax/health-monitor-frontend`. Container port **8080**, probe endpoint **`/healthz`**.
* Deployed as a `Deployment` with a `Service`, and exposed through an `HTTPRoute` (or optionally an `Ingress`).
* There is no server-side logic and no reverse proxy to the backend. At container start, an entrypoint script renders
  `/config.json` from environment variables, and the app running in the browser fetches it:
  * `VITE_API_BASE_URL` (required): the **public, browser-reachable origin** of the backend, e.g.
    `https://health.example.com`, **without** a path: the frontend itself appends `/api/v1/...`. Never use a
    cluster-internal `Service` DNS name. It defaults to `https://<backend route hostname>`. It must not be empty: the
    container fails to start without it.
  * `VITE_KEYCLOAK_URL` (required): the public Keycloak URL
  * `VITE_KEYCLOAK_REALM` (default `health-monitor`), `VITE_KEYCLOAK_CLIENT_ID` (default `health-monitor-frontend`)
* **Depends on the backend REST API**, which the browser calls with a `Bearer` token from keycloak-js. If the frontend and
  the backend have different origins, the backend's CORS allowed origins (`CORS_ALLOWED_ORIGINS`) must include the
  frontend's origin. Derive the default from the frontend's route hostname.
* Authenticates users against Keycloak in the browser (keycloak-js, public client).
* `readOnlyRootFilesystem: true` does not work out of the box, because the entrypoint writes `config.json` into the
  document root and nginx needs writable cache/pid paths. Keep it `false` for the frontend unless the image is changed.

### Database (CloudNativePG)
* The CNPG operator is a **prerequisite** that is installed cluster-wide. Do not bundle the operator in this chart;
  document it as a requirement in the README.
* The chart creates a `postgresql.cnpg.io/v1` `Cluster` resource for the backend database. Put instances, storage size,
  storage class, resources, the PostgreSQL version/image and the bootstrap (`initdb` database and owner) in
  `values.yaml`.
* Connect the backend with the credentials that CNPG generates:
  * Secret `<cluster-name>-app` (keys: `username`, `password`, `host`, `port`, `dbname`, `uri`)
  * Read/write service `<cluster-name>-rw`
* Inject the credentials into the backend through `secretKeyRef`. Never put database passwords into `values.yaml` or
  ConfigMaps.
* Make backups (`barmanObjectStore` or the Barman Cloud plugin) and monitoring (`PodMonitor`) optional, and disable them
  by default.
* Allow using an existing external database instead of CNPG (`postgresql.cnpg.enabled: false` plus connection settings
  or an existing secret).

### Authentication (Keycloak)
* Keycloak handles authentication for both applications.
* Treat Keycloak as an **external dependency**: the chart configures the applications to use it and does not install
  Keycloak. If installing a Keycloak instance is ever needed, make it optional and disabled by default.
* Settings that must come from `values.yaml`:
  * `keycloak.url`: the public Keycloak base URL (frontend `VITE_KEYCLOAK_URL`, and the default for the backend)
  * `keycloak.backendUrl` (optional): the URL the backend uses for JWKS fetching, e.g. a cluster-internal service
  * `keycloak.realm` (default `health-monitor`)
  * `keycloak.frontendClientId` (default `health-monitor-frontend`): a public client with the standard flow
* The backend has **no client ID or client secret**. It does not check the audience (`verify_aud: False`) or the
  issuer, only the RS256 signature against the realm's JWKS. Do not invent backend client settings.
* The Keycloak realm/client setup (redirect URIs `https://<frontend host>/*`, web origins) is done outside this chart.
  Document what is needed in the README and `NOTES.txt`.

## Exposing the applications (Gateway API)

* The chart **must support the [Gateway API](https://gateway-api.sigs.k8s.io/)**. `HTTPRoute`
  (`gateway.networking.k8s.io/v1`) is the primary way to expose the backend and the frontend.
* Attach routes to an **existing** `Gateway` through configurable `parentRefs` (name, namespace, `sectionName`). The
  chart does not create the `Gateway` or `GatewayClass`: those belong to the cluster operator.
* Configurable per component: `hostnames`, path matches, `filters`, extra `rules`, annotations and labels.
* Typical setup: one hostname, with the backend on `PathPrefix /api` and the frontend on `/`. Do not rewrite paths:
  the backend serves `/api/v1/...` itself. In this setup the frontend and backend share an origin, so CORS is not
  strictly needed, but still set `CORS_ALLOWED_ORIGINS` to that origin. Separate hostnames must also work.
* Optionally expose `/docs` and `/openapi.json` of the backend (disabled by default).
* Keep classic `Ingress` support as an alternative for clusters without Gateway API, disabled by default. Enabling both
  for the same component should fail with a clear error message (`fail` in the templates).
* Do not render `HTTPRoute` resources if the Gateway API CRDs are missing. Check with
  `.Capabilities.APIVersions.Has "gateway.networking.k8s.io/v1"` and fail with a helpful message.

## Horizontal scaling

Both applications must be able to run with multiple replicas.

* Keep both applications stateless in Kubernetes: no `PersistentVolumeClaim`s, no local session state, no sticky
  sessions required. Shared state belongs in PostgreSQL or Keycloak.
* Per component: `replicaCount`, and an optional `HorizontalPodAutoscaler` (`autoscaling/v2`) with min/max replicas and
  CPU/memory targets. Do not render `spec.replicas` when the HPA is enabled.
* Per component: an optional `PodDisruptionBudget` (`minAvailable` or `maxUnavailable`). Make sure the default can never
  block node drains when there is only one replica.
* Default `topologySpreadConstraints` or pod anti-affinity that spreads replicas across nodes (soft, i.e.
  `ScheduleAnyway`/preferred), overridable in values.
* Use a rolling update strategy, readiness probes and graceful shutdown (`terminationGracePeriodSeconds`, optionally a
  `preStop` hook) so that scaling and rollouts cause no downtime.
* Always set resource requests, because the HPA needs them.
* Database migrations must run **once per release** in a dedicated `Job` (same image, `args: ["database-migrations"]`).
  Never run them in an init container or at startup of every backend replica: Alembic does not lock, so concurrent runs
  conflict.
  * Use a Helm hook `post-install,pre-upgrade` with `hook-delete-policy: before-hook-creation,hook-succeeded`.
    `pre-install` does not work with the bundled CNPG cluster: the `Cluster` and its `-app` Secret are created by the
    same release, so they do not exist yet. On install, the Job must wait until the database is reachable (retry
    with a `backoffLimit`, or a wait init container).
  * Set `backoffLimit`, `activeDeadlineSeconds` and `ttlSecondsAfterFinished`, and use the backend's pod and container
    security contexts.
* The database scales separately through the CNPG `Cluster` `instances` value. The backend connects to the `-rw` service.
  Read-only traffic may use `-ro` only if the backend supports that.

## Network policies

The chart includes `NetworkPolicy` resources (`networking.k8s.io/v1`), **enabled by default**, that allow only the
traffic the stack needs.

* Default deny: select every pod of the chart and deny all ingress and egress traffic that is not explicitly allowed.
* Allow **DNS egress** (UDP/TCP 53) to `kube-dns`/CoreDNS in `kube-system` for the pods that make outgoing connections
  (backend, migrations, database). Make the selectors configurable.
* **Frontend** (nginx serving static files only):
  * Ingress: from the Gateway/ingress controller pods only, on port 8080. The namespace and pod selectors of the gateway
    are configurable. Also allow the kubelet probes on `/healthz`; most CNIs allow these anyway.
  * Egress: **none**. The frontend pods make no outgoing connections: not to the backend (the browser calls it through
    the gateway), not to Keycloak (the browser talks to it directly), and they need no DNS. Do **not** add a
    frontend → backend rule.
* **Backend:**
  * Ingress: only from the Gateway/ingress controller, on the backend container port. All API traffic comes from
    browsers through the gateway. The frontend pods never call the backend.
  * Egress: to the CNPG database pods on 5432, DNS, and Keycloak at `KEYCLOAK_URL` (server-side JWKS fetch for
    token validation).
* **Migrations `Job`:** no ingress. Egress only to the database on 5432 and DNS, not to Keycloak.
* **Database (CNPG instance pods,** selected by `cnpg.io/cluster: <cluster-name>`):
  * Ingress on 5432 from the backend pods and from the other instances of the same cluster (replication).
  * Ingress on 8000 (instance manager status) and 5432 from the CNPG operator. The operator namespace and labels are
    configurable and default to `cnpg-system` / `app.kubernetes.io/name: cloudnative-pg`.
  * Ingress on 9187 (metrics) from the monitoring namespace, but only when monitoring is enabled.
  * Egress to the Kubernetes API server (the instance manager needs it), to other instances of the cluster, and to the
    object store when backups are enabled.
* **Keycloak is external**, so the backend's egress target must be configurable: a namespace/pod selector (and port,
  e.g. 8080) if `KEYCLOAK_URL` points at an in-cluster service, or `ipBlock` CIDRs on 443 if it runs outside the
  cluster. If the backend reaches Keycloak through the cluster's own Gateway/load balancer, the egress rule must allow
  that address instead.
* Prometheus scraping of the applications: an optional ingress rule from the monitoring namespace.
* Provide `extraIngress`/`extraEgress` per component for site-specific rules. Allow turning policies off globally
  (`networkPolicy.enabled`).
* Use the same pod selector labels as the Deployments. Never select pods outside this release.
* Test the policies: render them with `helm template`, and if a cluster with a CNI that enforces policies is available
  (for example kind with Calico or Cilium), verify that the allowed paths work and the others are blocked.

## Configuration of the applications

* The environment variables of both applications are listed in the sections above. Take them from there, and check the
  application repositories (linked above) when upgrading `appVersion`, because new releases may add settings. Do not
  invent variables. If something is unclear, ask.
* Derive the cross-application defaults from one place in `_helpers.tpl`, so they cannot drift apart: the backend
  origin for `VITE_API_BASE_URL`, the frontend origin for `CORS_ALLOWED_ORIGINS`, and the Keycloak URL/realm.
* Keep image repository, tag and pull policy separate for the backend and the frontend. The tag defaults to the chart's
  `appVersion` where that makes sense.

## Chart conventions

* Standard layout: `Chart.yaml`, `values.yaml`, `values.schema.json`, `templates/`, `templates/_helpers.tpl`,
  `templates/NOTES.txt`, `templates/tests/`.
* Group values by component: `backend`, `frontend`, `postgresql` (CNPG), `keycloak`, plus global settings such as
  `imagePullSecrets` and `nameOverride`.
* Each component has: `enabled`, `replicaCount`, `image`, `resources`, `podSecurityContext`/`securityContext`,
  `service`, `httpRoute`, `ingress`, `autoscaling`, `podDisruptionBudget`, `networkPolicy`, `nodeSelector`,
  `tolerations`, `affinity`, `topologySpreadConstraints`, `env`/`extraEnv`, liveness/readiness probes.
* Use the recommended `app.kubernetes.io/*` labels, plus an `app.kubernetes.io/component` label (`backend`,
  `frontend`, `database`). Define names and labels in `_helpers.tpl`.
* Secure defaults: non-root, `readOnlyRootFilesystem` where possible, dropped capabilities, no privilege escalation.
* Document every value in `values.yaml` with comments, and keep `values.schema.json` and the README in sync with
  `values.yaml`.
* Bump the chart `version` in `Chart.yaml` for every change to the chart (SemVer).

## Validation

Run these before you consider a change done:

```shell
helm lint .
helm template test . > /dev/null
helm template test . --set postgresql.cnpg.enabled=false   # and other relevant value combinations
helm template test . --api-versions gateway.networking.k8s.io/v1   # HTTPRoutes render
helm template test . --set backend.autoscaling.enabled=true --set frontend.autoscaling.enabled=true
helm template test . --set networkPolicy.enabled=false
```

If they are available, also run `kubeconform` (with the CNPG and Gateway API CRD schemas) and `helm unittest`.

## Git

* Commit or push only when asked.
* Never commit secrets, real credentials or Keycloak client secrets.
