# Roadmap

## Ticketing app
- [x] Base: namespace, API deployment, service, configmap
- [x] MySQL StatefulSet with persistent storage
- [x] Dev overlay with generated secrets
- [x] Angular client Deployment + Service
- [ ] Ingress (ingress-nginx) routing `/` to client and `/api`, `/ws` to API
- [ ] HorizontalPodAutoscaler for the API
- [ ] PodDisruptionBudget for the API
- [ ] NetworkPolicies: default deny, allow API → MySQL only
- [ ] Prod overlay (3 replicas, stricter resources, anti-affinity)

## Packaging & delivery
- [ ] Helm chart for the Ticketing app with values per environment
- [ ] Argo CD Application manifests (GitOps)
- [ ] Image tag bump via CI

## Platform add-ons
- [ ] cert-manager with a Let's Encrypt ClusterIssuer
- [ ] External Secrets Operator backed by AWS Secrets Manager
- [ ] kind cluster config + bootstrap script for local development

## Quality
- [x] yamllint + kubeconform CI
- [ ] Policy checks with kube-linter or Kyverno CLI
- [ ] Ephemeral kind cluster in CI that applies the dev overlay and smoke-tests it
