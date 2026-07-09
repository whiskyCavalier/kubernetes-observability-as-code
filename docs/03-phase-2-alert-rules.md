# Phase 2 — Alert Rules

See `alert-rules/cluster-health-rules.yaml` for the PrometheusRule CRs
implementing the Phase 0 table exactly. Each rule includes a `runbook_url`
annotation pointing at the relevant section of `docs/06-runbook.md` — so
whoever is paged has one click to the remediation steps, not a search.
