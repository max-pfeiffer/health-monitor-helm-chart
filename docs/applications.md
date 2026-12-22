# Applications reference

Facts about the backend and the frontend that the chart depends on. Verify them against the app repositories when
bumping image tags:

* Backend: <https://github.com/max-pfeiffer/health-monitor-backend> (`app/config.py`, `entrypoint.sh`, `Containerfile`)
* Frontend: <https://github.com/max-pfeiffer/health-monitor-frontend> (`40-runtime-config.sh`, `nginx.conf`,
  `Containerfile`)

## Backend

* Python FastAPI app (uvicorn, one process per container), with SQLModel/SQLAlchemy, psycopg2 and Alembic.
* Image `docker.io/pfeiffermax/health-monitor-backend`, `USER 1000`, port **8000**.
* The entrypoint **requires a command argument**. Without one it exits with code 104:
  * `args: ["health-monitor-backend"]`: the API server (Deployment)
  * `args: ["database-migrations"]`: `alembic upgrade head`, then `alembic check` (Job)
* Endpoints:
  * `/api/v1/...`: REST API
  * `/healthz`: liveness, no dependencies
  * `/readyz`: readiness, runs `SELECT 1` against the database
  * `/docs`, `/openapi.json`: Swagger UI; `/` redirects to `/docs`
  * **No metrics endpoint**: no ServiceMonitors/PodMonitors or scraping rules
* SQLAlchemy engine with default pooling (`pool_size=5`, `max_overflow=10`, `pool_pre_ping=True`): **up to 15
  connections per process**. Reconnects after a CNPG failover.
* matplotlib writes to `MPLCONFIGDIR=/tmp/matplotlib`. With `readOnlyRootFilesystem: true`, mount an `emptyDir` at
  `/tmp`.
* Chart rendering with matplotlib is CPU-bound, so CPU-based autoscaling fits.
* Token validation: RS256 JWT against the realm's JWKS, fetched from Keycloak and cached for 15 minutes, with a
  refetch when it meets an unknown `kid`. User = `sub` claim.
  * **Known limitation (app, not chart):** the backend checks neither the audience nor the issuer. It accepts any
    token signed by the realm, including tokens issued to other clients. Do not try to fix this in the chart.

### Backend environment variables

| Variable | Default in app | Chart behaviour |
|---|---|---|
| `DATABASE_URL` | `postgresql+psycopg2://postgres:postgres@localhost:5432/health_monitor` | `secretKeyRef` to `database.existingSecret` / `database.secretKey` (default `uri`, as in CNPG's `<cluster>-app` Secret; `postgresql://…` works because SQLAlchemy defaults to psycopg2). |
| `KEYCLOAK_URL` | `http://localhost:8080` | `keycloak.backendUrl` (**required**): Keycloak's **cluster-internal** Service URL, e.g. `http://keycloak-service.keycloak.svc:8080`. The backend fetches `${KEYCLOAK_URL}/realms/${KEYCLOAK_REALM}/protocol/openid-connect/certs`. The backend does not verify the issuer, so the internal URL works. |
| `KEYCLOAK_REALM` | `health-monitor` | `keycloak.realm`, shared with the frontend |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | **Always set**. Default: **all** frontend public origins, plus `backend.extraCorsOrigins`. |
| `KEYCLOAK_JWKS_JSON` | unset | Test-only JWKS override. **Never expose it in values.** |

## Frontend

* Vue 3 single-page app / PWA, served by `nginxinc/nginx-unprivileged`. Image
  `docker.io/pfeiffermax/health-monitor-frontend`, `USER nginx` (uid 101, **non-numeric in the image**: the chart must
  set `runAsUser: 101`), port **8080**, probe endpoint `/healthz`.
* **No metrics endpoint** and no server-side logic. nginx does not forward anything to the backend.
* At startup, `40-runtime-config.sh` renders `/config.json` (served `no-store`) from environment variables, and the
  browser fetches it. That is why the document root must be writable: `readOnlyRootFilesystem: false`.

| Variable | Chart behaviour |
|---|---|
| `VITE_API_BASE_URL` | **Required** (the container fails to start if it is empty). The backend's public origin **without a path**: the app appends `/api/v1/...` itself. Never a cluster-internal URL. |
| `VITE_KEYCLOAK_URL` | **Required.** `keycloak.url`, the **public** Keycloak URL the browser uses |
| `VITE_KEYCLOAK_REALM` | `keycloak.realm` (default `health-monitor`) |
| `VITE_KEYCLOAK_CLIENT_ID` | `keycloak.frontendClientId` (default `health-monitor-frontend`) |

### Known rollout risk: asset mismatch
With several replicas and no sticky sessions, a browser can get the **new** `index.html` from a new pod while its
request for a hashed `/assets/*.js` file lands on an **old** pod. nginx's `try_files … /index.html` then answers with
HTML, and the browser rejects the script.

* Mitigations in the chart: `maxUnavailable: 0`, a short rollout, and readiness probes. The PWA service worker reduces
  the impact for returning users.
* The real fix belongs in the frontend image: `location /assets/ { try_files $uri =404; }` (the client retries after a
  reload). Mention this in the README. Do not work around it with sticky sessions.

## Public URLs

* Computed in `_helpers.tpl` only:
  * Frontend origins: `<global.publicScheme>://<hostname>` for **every** frontend route hostname, or
    `frontend.publicUrl`
  * Backend origin: `<global.publicScheme>://<first backend route hostname>`, or `backend.publicUrl`
* `global.publicScheme` defaults to `https`. TLS is terminated at the Gateway listener, with certificates managed
  outside the chart.
* `VITE_API_BASE_URL` = the backend origin. `CORS_ALLOWED_ORIGINS` = all frontend origins + extras.

## Database (external, CNPG)

* The chart creates no `postgresql.cnpg.io` resources, databases, roles or PVCs.
* Values:
  * `database.existingSecret` (**required**) and `database.secretKey` (default `uri`)
  * `database.maxConnections` (default `100`, PostgreSQL's default) and `database.reservedConnections` (default `10`:
    superuser, CNPG, admins). These are used for the connection-budget check (see CLAUDE.md).
* The Secret must be in the release namespace, because Kubernetes cannot reference Secrets across namespaces. If the
  CNPG cluster runs elsewhere, the Secret is replicated outside the chart (e.g. External Secrets). Document this.
* The backend talks to CNPG's `-rw` service, or to a CNPG `Pooler` (PgBouncer, outside the chart) when the connection
  budget is too small. Recommend a Pooler in the README for larger `maxReplicas`. The network policy selector must
  cover both cases (see `docs/networking.md`).

## Keycloak (external, same cluster, behind the same Gateway)

* Values:
  * `keycloak.url` (**required**): the public URL for the browser
  * `keycloak.backendUrl` (**required**): the internal Service URL for the backend
  * `keycloak.realm` (default `health-monitor`)
  * `keycloak.frontendClientId` (default `health-monitor-frontend`)
  * `keycloak.networkPolicy`: namespace, pod labels and port of the Keycloak pods (see `docs/networking.md`)
* The backend has no client ID or secret. Do not invent backend client settings.
* The realm and client setup is done outside the chart. Document it in the README and `NOTES.txt`: a public client with
  the standard flow, redirect URIs `<frontend origin>/*`, and web origins `<frontend origin>`.
* If the backend ever verifies the issuer, the internal URL keeps working only if Keycloak's `hostname` is set to the
  public URL (the issuer is then always public). Note this in the README.

## Database migrations

* Job using the backend image, `args: ["database-migrations"]`, the same `DATABASE_URL` Secret, and the backend's
  security contexts.
* Annotations:
  * `helm.sh/hook: pre-install,pre-upgrade`, `helm.sh/hook-delete-policy: before-hook-creation`
  * `argocd.argoproj.io/hook: PreSync`, `argocd.argoproj.io/hook-delete-policy: BeforeHookCreation`
* Do **not** delete the Job on success, so its logs stay available. Set `ttlSecondsAfterFinished` (default `86400`),
  `backoffLimit`, `activeDeadlineSeconds`, and `automountServiceAccountToken: false`.
* Do not use a chart-created ServiceAccount, because hooks run before regular resources. For the same reason, the
  migrations network policy does not exist yet during the **first** install, so the Job runs unrestricted once. This
  is accepted.
* Argo CD runs `PreSync` on **every** sync. `alembic upgrade head` is idempotent. `alembic check` fails if the models
  and the schema have drifted. That is intentional: it blocks deployments of an inconsistent schema.
* **Expand/contract:** the old backend pods serve against the new schema until the rollout finishes. Migrations must
  stay backward compatible with the previous backend version.
* **Manual rollback** (README):
  1. Set `migrations.rollback.enabled: true` and `migrations.rollback.revision: <rev>` (`required` when enabled). This
     sets `DATABASE_ALEMBIC_MIGRATION_ROLLBACK="true"` and `DATABASE_ALEMBIC_MIGRATION_REVISION=<rev>`.
  2. Sync with the **current** (newer) backend image, which contains the downgrade scripts.
  3. Set the backend image tag back and disable rollback again in the same commit.
  * Never enable rollback by default. While it is enabled, every sync downgrades again.
