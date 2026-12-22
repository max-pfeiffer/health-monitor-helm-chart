# Networking reference

## Exposing the applications (Gateway API v1.6.3)

* `HTTPRoute` (`gateway.networking.k8s.io/v1`) per component is the primary way to expose the apps, enabled by default.
* Routes attach to an **existing** Gateway through `parentRefs` (name, namespace, `sectionName`). The chart creates no
  `Gateway`/`GatewayClass`.
* The Gateway listener's `allowedRoutes` must allow the release namespace. Document this in the README and `NOTES.txt`.
* Configurable per component: `hostnames`, path matches, `filters`, `timeouts`, extra `rules`, annotations and labels.
* Typical setup: one hostname, with the backend on `PathPrefix /api` and the frontend on `/`. **No path rewrite**: the
  backend serves `/api/v1/...` itself. Separate hostnames must also work.
* `backend.httpRoute.exposeDocs` (default `false`) additionally routes `/docs` and `/openapi.json` to the backend.
* No `.Capabilities` checks. If the CRDs are missing, the API server or Argo CD reports the error.
* `Ingress` is an alternative for clusters without Gateway API, disabled by default. Enabling both `httpRoute` and
  `ingress` for one component makes the templates `fail`.

## Network policies

### Flavor
* `networkPolicy.enabled` (default `true`) and `networkPolicy.flavor`:
  * `cilium` (default): `CiliumNetworkPolicy` (`cilium.io/v2`)
  * `kubernetes`: `networking.k8s.io/v1` `NetworkPolicy`
* **Why Cilium:** traffic from the Cilium Gateway reaches the pods from Cilium's Envoy, with the reserved **`ingress`
  identity** ("the Cilium Envoy instance that handles ingress L7 traffic"). No standard `NetworkPolicy` selector can
  match it. It is allowed with `fromEntities: [ingress]`.
  * Cilium documents this for Cilium Ingress (Hubble shows the source as `(ingress)`). Gateway API uses the same
    Envoy, but the docs do not say so explicitly, so the phase 9 e2e test **must** confirm it with
    `hubble observe --to-pod <backend-pod>`.
* With the `kubernetes` flavor, the gateway source is a configurable namespace/pod selector.

### Explicit default-deny (critical)
Empty rules mean **opposite** things in the two flavors. In a Kubernetes `NetworkPolicy`, `ingress: [{}]` /
`egress: [{}]` **allows all**. In a `CiliumNetworkPolicy`, the same section **denies all**. Keep the two flavors in
separate templates and never share rule snippets between them.

* **Cilium** (documented in [Layer 3 policies](https://docs.cilium.io/en/stable/security/policy/layer3/)): an
  endpoint enters default-deny for a direction as soon as a policy that selects it contains an `ingress`/`egress`
  section. To deny a direction **without allowing anything**, Cilium's documented idiom is a section with a single
  empty rule: `egress: [{}]` or `ingress: [{}]`. Use this idiom **only in Cilium templates**, and only when the
  component has no allow rules in that direction (including `extraIngress`/`extraEgress`). Otherwise just render
  the allow rules.
* Do **not** use `ingressDeny`/`egressDeny` with `all` as a deny-all. It is not a documented pattern, and deny rules
  take precedence over every allow rule, so they would override `extraEgress`. Deny policies also support neither L7
  rules nor `toFQDNs`.
* Do not use `enableDefaultDeny`: it is not described in the Cilium docs we rely on.
* **Kubernetes:** always set `policyTypes: [Ingress, Egress]`. For "allow nothing", omit the `ingress`/`egress` list.
  **Never** render `- {}` here (it allows everything).
* `helm unittest` asserts the deny-all for each component and each flavor, and that the `kubernetes` flavor never
  contains an empty rule. Verify on a cluster with `hubble observe --verdict DROPPED`.

### Ports
Cilium and Kubernetes policies match **container (target) ports**, not Service ports: backend 8000, frontend 8080,
PostgreSQL 5432, Keycloak's container port (default `8080`).

### Values
* Global (`networkPolicy.*`): `enabled`, `flavor`, `gateway` (Cilium entity; or namespace/pod selectors for the
  `kubernetes` flavor), `dns` (default `k8s-app: kube-dns` in `kube-system`, port 53 UDP/TCP), `allowHostIngress`
  (default `false`; adds `fromEntities: [host]` if Cilium runs with `allow-localhost: policy`).
* `database.networkPolicy`: `namespace` (default: the release namespace), `podLabels` (**required**, e.g.
  `cnpg.io/cluster: <cluster>` or, with a Pooler, `cnpg.io/poolerName: <pooler>`), `port` (default `5432`), and
  alternatively `cidrs` for a database outside the cluster.
* `keycloak.networkPolicy`: `namespace` (**required**), `podLabels` (**required**; check them with
  `kubectl get pods -n <ns> --show-labels`, do not assume operator labels), `port` (default `8080`).
* Per component (`backend`, `frontend`, `migrations`): only `networkPolicy.extraIngress` and
  `networkPolicy.extraEgress`.
* Select pods by `app.kubernetes.io/instance` + `app.kubernetes.io/component`. Never select pods outside the
  release.

### Rules

| Pods | Ingress | Egress |
|---|---|---|
| Frontend | gateway → 8080; test pods → 8080 | **nothing** (no DNS either): the browser calls the backend and Keycloak |
| Backend | gateway → 8000; test pods → 8000 | DNS; database (`database.networkPolicy`); Keycloak pods (`keycloak.networkPolicy`) |
| Migrations Job | **nothing** | DNS; database |
| Helm test pods | **nothing** | DNS; backend pods 8000; frontend pods 8080 |

* Never add a frontend → backend or frontend → Keycloak rule.
* Neither app has a metrics endpoint, so there are no Prometheus rules.

### Keycloak behind the same Gateway (hairpin)
Keycloak's public URL resolves to the Cilium Gateway's address. If the backend called that URL, the traffic would
leave the pod towards the Gateway (Cilium's `ingress` identity / the load balancer IP) and re-enter it. That path is
hard to express in policies and adds a dependency on the Gateway.

* Therefore the backend **always** uses `keycloak.backendUrl` (the internal Service), and its egress rule targets
  the Keycloak **pods** (`toEndpoints` with namespace + pod labels on the container port).
* Calling the public URL from the backend (hairpin) is **not supported** by the default policies. If someone needs
  it, they add an `extraEgress` rule after checking with Hubble which identity/IP the traffic actually hits.
