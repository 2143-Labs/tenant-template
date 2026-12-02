# tenant-__TENANT__

Kubernetes manifests for the **__TENANT__** tenant on the 2143 cloud platform. Argo CD
deploys from this repository; the platform side of the tenant lives in
[2143-Labs/cloud-argo](https://github.com/2143-Labs/cloud-argo)
(`tenants/__TENANT__.yaml`, `docs/tenancy.md`).

## Getting access

Access follows from the Pocket ID group `tenant-__TENANT__-admin`; nothing else is
per person. On your own machine:

1. Install [tailscale](https://tailscale.com/download) and `kubelogin`
   (`brew install int128/kubelogin/kubelogin`, `kubectl krew install oidc-login`,
   or `kubelogin-oidc` on Nix).
2. Join the platform tailnet and sign in with Pocket ID:

   ```bash
   tailscale up --login-server https://net.cloud.2143.me
   ```

   Keep tailscale's DNS on (the default): `kube.cloud.2143.me` resolves to the
   API only inside the tailnet. The tailnet reaches the Kubernetes API and
   nothing else.
3. Fetch the shared kubeconfig and sign in:

   ```bash
   curl -fsSLo ~/.kube/cloud.yaml https://raw.githubusercontent.com/2143-Labs/cloud-argo/main/docs/kubeconfig.yaml
   export KUBECONFIG=~/.kube/cloud.yaml
   kubectl get ns          # opens a browser for Pocket ID; rerun if it times out
   kubectl create ns t-__TENANT__-web
   kubectl config set-context --current --namespace t-__TENANT__-web
   kubectl auth whoami     # group oidc:tenant-__TENANT__-admin
   ```

4. Web UIs, both through Pocket ID:
   - Argo CD: <https://argo.cloud.2143.me>, project `__TENANT__`.
   - OpenBao: <https://bao.cloud.2143.me/ui/>, namespace `t-__TENANT__`, method OIDC,
     role `tenant`.

## What you have

|Thing|Value|
|---|---|
|Namespaces|None to start. Create them with `kubectl create ns t-__TENANT__-<name>` (lowercase), up to 5. `kubectl delete ns` removes one and everything in it.|
|Quota|One budget shared across all your namespaces. See it with `kubectl describe resourcequota` and `kubectl describe limitrange` in any of them.|
|Argo CD Applications|namespace `t-__TENANT__-argo`, project `__TENANT__`|
|Public hostnames|`*.__TENANT__.cloud.2143.me` (Gateway `t-__TENANT__` in namespace `traefik`, wildcard certificate already issued)|
|Secrets|OpenBao namespace `t-__TENANT__`, KV mount `kv`; read them with an ExternalSecret against the SecretStore `openbao`, which exists in every namespace you create|
|Storage|StorageClass `local-path`: a directory on one node, not replicated, and deleted with its namespace. Back up anything you cannot lose. CloudNativePG is not available in tenant namespaces yet.|

Every pod runs under gVisor with Pod Security `restricted`: each container must
set `runAsNonRoot: true`, `allowPrivilegeEscalation: false`,
`capabilities: {drop: [ALL]}` and `seccompProfile: {type: RuntimeDefault}`
(pod or container level), or the pod is refused. Pods can
reach the internet and each other, not the Kubernetes API, the nodes or other
tenants. Services are ClusterIP only; expose things through an HTTPRoute.

The platform owns the baseline objects in each namespace (the default-deny and
allow NetworkPolicies, the LimitRange, the `eso` ServiceAccount, the
`openbao` SecretStore and the `openbao-ca` ConfigMap): you can read them, not
change them. You also cannot create NetworkPolicies, cert-manager objects,
EndpointSlices or SecretStores.

## Deploying

Create the namespace first: `kubectl create ns t-__TENANT__-web`.

Create an Application in `t-__TENANT__-argo` that points at a path in this repository:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web
  namespace: t-__TENANT__-argo
spec:
  project: __TENANT__
  source:
    repoURL: https://github.com/2143-Labs/tenant-__TENANT__.git
    targetRevision: main
    path: web
  destination:
    server: https://kubernetes.default.svc
    namespace: t-__TENANT__-web
  syncPolicy:
    automated: {prune: true, selfHeal: true}
```

Argo syncs as your tenant's deployer account, with the same rights you have in
your namespaces. It cannot create Roles, RoleBindings, NetworkPolicies,
ResourceQuotas or LimitRanges; create Roles and RoleBindings with `kubectl`
instead. Create a namespace with `kubectl create ns` before an Application
targets it.

Route a hostname to a Service with an HTTPRoute:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app
  namespace: t-__TENANT__-web
spec:
  parentRefs:
    - {group: gateway.networking.k8s.io, kind: Gateway, name: t-__TENANT__, namespace: traefik}
  hostnames: [app.__TENANT__.cloud.2143.me]
  rules:
    - backendRefs: [{name: app, port: 80}]
```

Read a secret you stored in OpenBao at `kv/app` (keys `password`, ...):

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: app
  namespace: t-__TENANT__-web
spec:
  refreshInterval: 1h
  secretStoreRef: {kind: SecretStore, name: openbao}
  target: {name: app}
  dataFrom:
    - extract: {key: app}
```

This repository is public: never commit secrets here, put them in OpenBao.
