# Phase 3 — Dashboards

See `dashboards/cluster-health-overview.json`. Panels: node status grid,
pod restart rate by namespace, OOMKill events timeline, PVC usage
heatmap, and certificate expiry countdown table.

## Step-by-step
```bash
kubectl apply -f dashboards/cluster-health-overview-configmap.yaml -n monitoring
# Grafana's sidecar (enabled by default in kube-prometheus-stack) auto-
# discovers ConfigMaps labeled grafana_dashboard=1 and loads them —
# no manual import through the UI.
```
