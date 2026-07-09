# Project 5: Observability-as-Code

## Problem Statement
Project 1 already has Kafka-specific dashboards. This project generalizes
the pattern to **cluster-wide** OpenShift/Kubernetes observability — node
health, pod restarts, OOMKills, CrashLoopBackOff detection — packaged as a
reusable, versioned Helm-based bundle that could be dropped into any
cluster (not just this portfolio's), demonstrating the "observability as
a platform capability" mindset rather than one-off dashboards per app.

## Scope
- kube-prometheus-stack, pinned and configured via a single `values.yaml`
- Alert rules for: node NotReady, OOMKilled containers, CrashLoopBackOff,
  PVC nearly full, certificate expiry
- A Grafana dashboard for cluster-wide health (not Kafka-specific — that
  lives in Project 1)
- Alertmanager routing: severity-based routing to different receivers
  (a stand-in for PagerDuty/Slack — documented as a config point)

## Phase Index
| Phase | Contents |
|---|---|
| 0 | Planning — what to alert on, alert fatigue avoidance (`docs/01-phase-0-planning.md`) |
| 1 | Helm-based stack deployment (`docs/02-phase-1-deployment.md`, `helm/`) |
| 2 | Alert rules (`docs/03-phase-2-alert-rules.md`, `alert-rules/`) |
| 3 | Dashboards (`docs/04-phase-3-dashboards.md`, `dashboards/`) |
| — | Algorithms: alert deduplication/grouping logic (`docs/05-algorithms.md`) |
| — | Runbook (`docs/06-runbook.md`) |

See [`diagrams/observability-pipeline.mmd`](diagrams/observability-pipeline.mmd).
