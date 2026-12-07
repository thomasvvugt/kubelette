<div align="center">
  <img src="docs/logo.png" alt="Kubelette" width="440">
  <p><strong>A roulette table where every pocket is a Kubernetes pod.</strong><br>
  The load-balanced round-robin pick <em>is</em> the spin result.</p>
</div>

## Showcase

![Kubelette wheel in the browser](docs/screenshot.png)

A European wheel of 37 nginx pods, `table-0` through `table-36` sits behind one ClusterIP Service.

```mermaid
flowchart LR
    B[Browser / SPIN button] -->|HTTP /| W[Gateway :80]
    B -->|HTTP /api/| W
    W -->|/api → rewrite /| T["Service: table"]
    W -->|/| U["Service: webui"]
    T --> P0[table-0 · green]
T --> P1[table-1 · red]
T --> P2[table-2 · black]
T --> PX["… table-36 · red"]
```

`GET /api/` returns `{"number": <0-36>}`, the identity of whichever pod
answered, nothing more. Every pod stamps its own identity at startup via a
StatefulSet postStart hook; the pod ordinal *is* the number. The web UI
derives pocket color and does all rendering; the pods stay dumb storage.

## Quickstart (minikube)

Full recipe: [docs/setup-minikube.md](docs/setup-minikube.md).

```sh
minikube start --driver podman --cni cilium
# one-time Gateway API prep (CRDs, GatewayClass, traefik :80), see the docs
helm install kubelette charts/kubelette -n roulette --create-namespace
sudo minikube tunnel &
echo '127.0.0.1 kubelette.minikube.local' | sudo tee -a /etc/hosts
open http://kubelette.minikube.local
```

Spin a few times from the terminal:

```sh
for i in 1 2 3 4 5; do curl -s http://kubelette.minikube.local/api/; echo; done
```

## API

`api/openapi.yaml` is the contract. One operation:

|             |                                                                                  |
|-------------|----------------------------------------------------------------------------------|
| `GET /api/` | → `{"number": 0-36}` (color is client-side; 0 green, standard red/black mapping) |

## Chart

`charts/kubelette` (Helm v3). Key values:

| Value                | Default                    | Meaning                             |
|----------------------|----------------------------|-------------------------------------|
| `wheel.size`         | `37`                       | Table pods; ordinal = number        |
| `wheel.image`        | `nginx:1.27-alpine`        | Stock image, no custom builds       |
| `domain`             | `kubelette.minikube.local` | Public hostname                     |
| `gatewayAPI.enabled` | `true`                     | Gateway + HTTPRoute (traefik class) |
| `ingress.enabled`    | `false`                    | nginx Ingress fallback template     |

Exposure is Gateway API-first. On a cluster without a Gateway API
implementation, switch to the classic Ingress template:

```sh
helm install kubelette charts/kubelette -n roulette --create-namespace \
  --set gatewayAPI.enabled=false --set ingress.enabled=true
```

CI lints and renders the chart with both value sets (`.github/workflows/ci.yaml`).

## Why

It is a small, honest demo of cloud-native primitives doing one weird job:

- **StatefulSets as identity**: one pod per ordinal; the pod name carries state.
- **Service load-balancing as gameplay**: kube-proxy round-robin = the wheel.
- **Gateway API as the front door**: HTTPRoute with a `replacePrefixMatch`
  URL rewrite is the whole `/api` mapping.
- **Zero images built**: stock nginx + ConfigMaps + a postStart shell line.

## License

AGPL-3.0, see [LICENSE](LICENSE).
Source: <https://github.com/thomasvvugt/kubelette>.
