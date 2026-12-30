# Kubernetes Platform

![Validate](https://github.com/zaidnilawfer/k8s-platform/actions/workflows/validate.yml/badge.svg)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.30-326CE5)
![Kustomize](https://img.shields.io/badge/Kustomize-overlays-blue)

Kubernetes manifests for running the
[Ticketing system](https://github.com/zaidnilawfer/Ticketing-Serverside)
(Spring Boot API with MySQL) using **Kustomize** bases and per-environment
overlays. The manifests follow production defaults: restricted Pod Security,
probes, resource requests, zero-downtime rollouts and no secrets in git.

## Layout

```
apps/
└── ticketing/
    ├── base/                 # Namespace, API, client, MySQL, Ingress, HPA, PDB, NetworkPolicies
    └── overlays/
        └── dev/              # 1 replica, generated secrets, image tags, ticketing.localtest.me
```

## Architecture

```mermaid
flowchart LR
    U((Browser)) --> ING
    subgraph ns["namespace: ticketing (PSS restricted)"]
        ING["Ingress (nginx)"] -- "/" --> CSVC
        ING -- "/api, /ws" --> SVC
        CSVC["Service<br/>ticketing-client :80"] --> UI["Deployment<br/>ticketing-client"]
        API["Deployment<br/>ticketing-api"] -->|JDBC :3306| DB["StatefulSet<br/>ticketing-mysql"]
        DB --- PVC[(PVC 5Gi)]
        SVC["Service<br/>ticketing-api :8080"] --> API
        CM[ConfigMap] -.-> API
        SEC[Secret<br/>generated] -.-> API & DB
    end
```

## Quick start (kind)

```bash
# Cluster with ports 80/443 mapped to the host, plus ingress-nginx
cat <<EOF | kind create cluster --name platform --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    labels:
      ingress-ready: "true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
      - containerPort: 443
        hostPort: 443
EOF
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
# metrics-server is needed for the HPA (kind needs --kubelet-insecure-tls)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl -n ingress-nginx wait --for=condition=ready pod \
  -l app.kubernetes.io/component=controller --timeout=120s


cd apps/ticketing/overlays/dev
cp secrets.env.example secrets.env      # set real passwords
kubectl apply -k .

kubectl -n ticketing get pods -w
open http://ticketing.localtest.me     # localtest.me resolves to 127.0.0.1
```

## Production defaults

| Concern | How it's handled |
| --- | --- |
| Security | `pod-security.kubernetes.io/enforce: restricted`, numeric non-root UIDs, dropped capabilities, no service account token |
| Immutable containers | The client runs with `readOnlyRootFilesystem: true`; only `/tmp` is writable, through a size-capped `emptyDir` |
| Availability | Rolling updates with `maxUnavailable: 0`, readiness gating, and a PodDisruptionBudget (`maxUnavailable: 1`) so node drains never take the API fully down |
| Scaling | HPA scales the API from 2 to 6 pods on CPU (70% of request). It scales up fast and down slowly. It owns the replica count, so the Deployment doesn't set one |
| Slow starts | `startupProbe` protects the Spring Boot boot time from liveness restarts |
| Resources | CPU/memory requests on every container, memory limits |
| Secrets | `secretGenerator` from a git-ignored env file. External Secrets is on the roadmap. |
| Network | Default-deny NetworkPolicies: only ingress-nginx → client/API :8080, API → MySQL :3306, and DNS are allowed |
| State | MySQL as a StatefulSet with a headless Service and a PVC template |
| Routing | One Ingress, one origin: `/api` and `/ws` go to the API, `/` to the client (no CORS needed). Timeouts are raised for long-lived WebSockets. |

## Network policies

[`network-policies.yaml`](apps/ticketing/base/network-policies.yaml) starts
the namespace at **deny all** and opens only these flows:

| From | To | Port |
| --- | --- | --- |
| `ingress-nginx` namespace | client, API | 8080 |
| API | MySQL | 3306 |
| every pod | kube-dns | 53 (UDP and TCP) |

Anything else is blocked: other namespaces can't reach MySQL, and the client
can't talk to the database directly. Enforcement needs a CNI that supports
NetworkPolicy (Calico, Cilium, or kind's kindnet v0.24+).

Quick check once deployed:

```bash
# Should time out: a pod in another namespace can't reach MySQL
kubectl run probe --rm -it --image=busybox:1.36 --restart=Never -- \
  nc -zv -w 3 ticketing-mysql.ticketing.svc.cluster.local 3306
```

## Images

| Workload | Image | Notes |
| --- | --- | --- |
| API | `ghcr.io/zaidnilawfer/ticketing-server` | Spring Boot on :8080 |
| Client | `ghcr.io/zaidnilawfer/ticketing-client` | Must be built on an **nginx-unprivileged** base (UID 101, port 8080), because the restricted policy rejects root containers |

## CI

Every push runs `yamllint`, then renders each overlay with `kubectl kustomize`
and validates the output against the Kubernetes 1.30 schemas using
`kubeconform -strict`.

See the [roadmap](ROADMAP.md).
