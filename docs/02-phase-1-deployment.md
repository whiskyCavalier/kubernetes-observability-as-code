# Phase 1 — Deployment

## Objective
One `helm install` (or ArgoCD Application) stands up Prometheus, Grafana,
and Alertmanager, fully configured via `helm/values.yaml` — no manual
post-install clicking in the Grafana UI.

## Step-by-step
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --values helm/values.yaml
```

## Verification checklist
- [ ] `kubectl get pods -n monitoring` shows Prometheus, Grafana,
      Alertmanager, and node-exporter all Running
- [ ] Grafana is reachable and the pre-provisioned dashboard (Phase 3)
      loads without manual import
