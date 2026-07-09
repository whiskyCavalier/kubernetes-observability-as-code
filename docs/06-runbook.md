# Runbook — Cluster Health Alerts

## Node NotReady
1. `kubectl describe node <node>` — check `Conditions` section for the
   specific reason (disk pressure, memory pressure, network unavailable,
   kubelet not posting status).
2. If it's a `kind` node (this is a dev/portfolio cluster), often a
   Docker Desktop resource constraint — check host machine resources.
3. In a real cloud cluster: check the underlying VM/instance health in
   the cloud provider console — this is infrastructure-layer, not
   Kubernetes-layer.

## OOMKilled
1. `kubectl describe pod <pod>` — confirm `Last State: Terminated,
   Reason: OOMKilled`.
2. Check if this is a genuine memory leak (usage climbs steadily over
   hours) vs. a limit set too low for a legitimate spike (usage jumps
   right at a known heavy operation, e.g. batch job start).
3. Fix is a `LimitRange`/`resources.limits.memory` change in the owning
   team's manifests — reviewed and merged like any other change, not a
   `kubectl edit` on the running pod.

## CrashLoopBackOff
1. `kubectl logs <pod> --previous` — the crash reason is almost always in
   the previous container's logs.
2. Common causes: bad config (missing env var/secret), failing readiness/
   liveness probe with too-short a timeout, or a genuine application bug
   in the last deployed image — check what changed most recently in git.

## PVC Nearly Full
1. Identify what's consuming space: `kubectl exec <pod> -- du -sh /path/*`
2. Either the retention/cleanup policy for that PVC's data is
   misconfigured (fix at the source), or genuinely needs a resize
   (`kubectl edit pvc` for a StorageClass supporting expansion — verify
   `allowVolumeExpansion: true` first).

## TLS Cert Expiring Soon
1. Check the issuing mechanism (cert-manager `Certificate`/`Issuer`
   resources) — if cert-manager is supposed to auto-renew, this alert
   firing means the automatic renewal itself has failed
   (`kubectl describe certificate <name>` for the specific error), which
   is the actual thing to fix, not the expiry date itself.
