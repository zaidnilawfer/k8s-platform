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
    ├── base/                 # Namespace, API Deployment/Service/ConfigMap, MySQL StatefulSet
    └── overlays/
        └── dev/              # 1 replica, generated secrets, image tag
```

## Architecture

```mermaid
flowchart LR
    subgraph ns["namespace: ticketing (PSS restricted)"]
        API["Deployment<br/>ticketing-api"] -->|JDBC :3306| DB["StatefulSet<br/>ticketing-mysql"]
        DB --- PVC[(PVC 5Gi)]
        SVC["Service<br/>ticketing-api :8080"] --> API
        CM[ConfigMap] -.-> API
        SEC[Secret<br/>generated] -.-> API & DB
    end
```

## Quick start (kind)

```bash
kind create cluster --name platform

cd apps/ticketing/overlays/dev
cp secrets.env.example secrets.env      # set real passwords
kubectl apply -k .

kubectl -n ticketing get pods -w
kubectl -n ticketing port-forward svc/ticketing-api 8080:8080
```

## Production defaults

| Concern | How it's handled |
| --- | --- |
| Security | `pod-security.kubernetes.io/enforce: restricted`, numeric non-root UIDs, dropped capabilities, no service account token |
| Availability | Rolling updates with `maxUnavailable: 0`, readiness gating |
| Slow starts | `startupProbe` protects the Spring Boot boot time from liveness restarts |
| Resources | CPU/memory requests on every container, memory limits |
| Secrets | `secretGenerator` from a git-ignored env file. External Secrets is on the roadmap. |
| State | MySQL as a StatefulSet with a headless Service and a PVC template |

## CI

Every push runs `yamllint`, then renders each overlay with `kubectl kustomize`
and validates the output against the Kubernetes 1.30 schemas using
`kubeconform -strict`.

See the [roadmap](ROADMAP.md).
