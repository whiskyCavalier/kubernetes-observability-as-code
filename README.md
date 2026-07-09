# Kubernetes Observability-as-Code (Prometheus, Grafana, Alertmanager)

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)

A reusable, **fully Helm-configured Kubernetes observability stack** —
Prometheus, Grafana, and Alertmanager deployed via a single `values.yaml`,
with alert rules designed around a deliberate **alert-on-symptoms, not
causes** philosophy to avoid the alert fatigue that makes real on-call
rotations stop trusting their pages.

## What's included

- `kube-prometheus-stack` Helm values, pinned and fully declarative
- Alert rules for: Node NotReady, OOMKilled containers, CrashLoopBackOff,
  PVC nearly full, TLS certificate expiry — each with a documented reason
  it's actionable, not noisy
- Severity-based Alertmanager routing (warning vs. critical, different
  repeat intervals)
- A cluster-wide health Grafana dashboard, auto-provisioned via ConfigMap
  sidecar (no manual UI import)

## Why "alert on symptoms, not causes"

Alerting on every individual pod restart floods on-call with noise most
of which self-heals. This repo's rules alert on the **pattern** that
actually requires human judgement (5+ restarts in 10 minutes = broken
deploy, not a one-off blip) — documented explicitly in
[docs/01-phase-0-planning.md](docs/01-phase-0-planning.md).

## Documentation

| Doc | Contents |
|---|---|
| [docs/01-phase-0-planning.md](docs/01-phase-0-planning.md) | What we alert on and why, alert-fatigue avoidance |
| [docs/02-phase-1-deployment.md](docs/02-phase-1-deployment.md) | Helm deployment steps |
| [docs/03-phase-2-alert-rules.md](docs/03-phase-2-alert-rules.md) | Alert rule design |
| [docs/04-phase-3-dashboards.md](docs/04-phase-3-dashboards.md) | Dashboard auto-provisioning |
| [docs/05-algorithms.md](docs/05-algorithms.md) | Alertmanager grouping/deduplication algorithm (pseudocode) |
| [docs/06-runbook.md](docs/06-runbook.md) | Per-alert remediation steps |

## Diagram

See [`diagrams/observability-pipeline.mmd`](diagrams/observability-pipeline.mmd).

## Quick Start

```bash
git clone https://github.com/whiskyCavalier/kubernetes-observability-as-code.git
cd kubernetes-observability-as-code
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace --values helm/values.yaml
kubectl apply -f alert-rules/cluster-health-rules.yaml
kubectl apply -f dashboards/cluster-health-overview-configmap.yaml -n monitoring
```

## Related Projects

Part of a 6-project platform engineering portfolio, alongside Kafka
JMX-specific dashboards in
[kafka-kubernetes-gitops](https://github.com/whiskyCavalier/kafka-kubernetes-gitops).

## Keywords

Kubernetes observability, Prometheus alert rules, Grafana dashboards as
code, Alertmanager routing, kube-prometheus-stack, alert fatigue
avoidance, SRE monitoring, DevOps observability, OpenShift monitoring,
platform engineering portfolio project.

## Author

**Arvind Vijay**

## License

MIT — see [LICENSE](LICENSE).
