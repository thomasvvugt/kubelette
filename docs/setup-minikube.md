# Setup: minikube (podman, cilium) + traefik Gateway API

Recipe for a fresh local cluster on macOS (podman machine) that serves
kubelette over **Gateway API** via the minikube traefik addon, then runs
the chart and verifies the wheel. ~10 minutes. Uses the default `minikube`
profile; a generic, reusable cluster, not dedicated to this chart.

## 1. Cluster

```sh
podman machine start          # if not already running
minikube start --driver podman --cni cilium
kubectl config use-context minikube
```

## 2. Traefik Gateway support (one-time cluster prep)

The addon ships traefik with its `web` entrypoint on **:8000** and *without*
the Gateway API provider, and the cluster has no Gateway API CRDs. None of
this belongs to the kubelette chart, it is provider setup. (No traefik
addon and no Gateway API on your cluster? Skip to the
[Ingress fallback](#6-fallback-classic-ingress-instead) and install
`--set gatewayAPI.enabled=false --set ingress.enabled=true` instead.)

### 2a. Gateway API CRDs (v1.7.0 experimental)

Client-side apply overflows the 256 KiB annotation limit, hence
`--server-side`:

```sh
curl -sL https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/experimental-install.yaml \
  | kubectl apply --server-side -f -
```

### 2b. GatewayClass

The addon does not create one:

```sh
kubectl apply -f - <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: traefik
spec:
  controllerName: traefik.io/gateway-controller
EOF
```

### 2c. Traefik deployment patch

Three changes: `web` entrypoint `:8000` → `:80`, add the
`--providers.kubernetesgateway=true` arg, and containerPort 8000 → 80 (hostPort 80 stays, that is how the traffic
reaches traefik):

```sh
kubectl -n kube-system get deploy traefik -o yaml > /tmp/traefik.yaml

sed -E -i '' \
  -e '/--entryPoints\.web\.address=:8000\/tcp/a\
        - --providers.kubernetesgateway=true
' \
  -e 's/--entryPoints\.web\.address=:8000/--entryPoints.web.address=:80/' \
  -e 's/containerPort: 8000/containerPort: 80/' \
  /tmp/traefik.yaml

# A hostPort cannot swap during a rolling update; scale to 0 first.
kubectl -n kube-system scale deploy traefik --replicas=0
# The deployment is Helm-managed by the addon: delete + reapply to avoid
# apply-conflicts with its last-applied-configuration annotation.
kubectl -n kube-system delete deploy traefik
kubectl -n kube-system apply -f /tmp/traefik.yaml
kubectl -n kube-system rollout status deploy/traefik --timeout=180s
```

The rollout status must complete; if a new pod sits `Pending`, an old pod
still owns hostPort 80 (make sure replicas were scaled to 0 first).

### 2d. RBAC

The addon's ClusterRole cannot watch Gateway API resources. The role name is
`traefik-kube-system` (check: `kubectl get clusterrole | grep traefik`):

```sh
kubectl replace --force -f - <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: traefik-kube-system
rules:
  - apiGroups: [""]
    resources: ["services", "endpoints", "endpointslices", "secrets",
                "namespaces", "pods", "nodes", "configmaps"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["discovery.k8s.io"]
    resources: ["endpointslices"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingresses/status", "ingresses/finalizers"]
    verbs: ["update"]
  - apiGroups: ["traefik.io"]
    resources: ["*"]
    verbs: ["*"]
  - apiGroups: ["gateway.networking.k8s.io"]
    resources: ["*", "*/status"]
    verbs: ["*"]
EOF
kubectl -n kube-system rollout restart deploy/traefik
```

### 2e. Confirm

```sh
kubectl get gatewayclass traefik     # ACCEPTED must be True
```

## 3. Install kubelette

```sh
helm install kubelette charts/kubelette -n roulette --create-namespace
kubectl -n roulette get pods -l app.kubernetes.io/name=kubelette
```

Wait for all 37 table pods (`table-0` … `table-36`) to be Running, then check
the Gateway is programmed and the route attached:

```sh
kubectl -n roulette get gateway,httproute
```

## 4. Traffic: tunnel + DNS

The podman driver's NodePort is not reachable from the host; `minikube tunnel`
is the supported path. Leave it running in a terminal:

```sh
sudo minikube tunnel
```

Then make `*.minikube.local` resolve to the tunnel's local end (`127.0.0.1`). Either a single entry:

```sh
echo '127.0.0.1 kubelette.minikube.local' | sudo tee -a /etc/hosts
```

…or a catch-all for the whole zone with dnsmasq + a per-domain resolver
`/etc/hosts` cannot hold wildcards, but macOS honors `/etc/resolver/<zone>`.
On a nix-darwin machine this is declarative in the flake:

```nix
services.dnsmasq = {
  enable = true;
  addresses = { "minikube.local" = "127.0.0.1"; };
};
```

`darwin-rebuild switch` installs the dnsmasq launchd daemon on `127.0.0.1:53`
and the `/etc/resolver/minikube.local` file; every `*.minikube.local` name
then resolves to `127.0.0.1` for all applications.

## 5. Verify

```sh
# 37 distinct numbers over two full round-robin cycles:
for i in $(seq 1 74); do curl -s http://kubelette.minikube.local/api/; echo; done \
  | grep -o '"number":[0-9]*' | sort -u | wc -l     # expect 37

# Consecutive calls land on different pods:
for i in 1 2 3 4 5; do curl -s http://kubelette.minikube.local/api/; echo; done

# The web UI:
curl -s -o /dev/null -w '%{http_code}\n' http://kubelette.minikube.local/
```

Then open <http://kubelette.minikube.local> and SPIN.

## 6. Fallback: classic Ingress instead

If you skip the Gateway API prep entirely, deploy with the Ingress template (install the `ingress` addon if needed):

```sh
minikube addons enable ingress   # if no nginx ingress exists
helm install kubelette charts/kubelette -n roulette --create-namespace \
  --set gatewayAPI.enabled=false --set ingress.enabled=true
```

## Troubleshooting

- **Image pull fails in table pods** (podman DNS sinkhole known issue):
  point CoreDNS at public resolvers and drop the inherited wildcard sinkhole
  zone (suffix `ictu-sr.nl` in this setup):
  ```sh
  kubectl -n kube-system edit cm coredns   # forward . 8.8.8.8 1.1.1.1
  kubectl -n roulette delete pod -l app.kubernetes.io/name=kubelette
  ```
- **Gateway stays `Programmed: False`**: re-check traefik args
  (`kubectl -n kube-system get deploy traefik -o yaml | grep kubernetesgateway`)
  and the ClusterRole rules; both are required for the controller to own the
  Gateway.
- **`/api/` returns the stock nginx welcome page**: the table pods stamp their
  identity JSON into `/usr/share/nginx/html/index.html` at startup; pods
  started before the postStart hook ran (or an old release) still have the
  default page; `helm upgrade` + `kubectl -n roulette delete pod
  -l app.kubernetes.io/component=table` to re-run the hook.
