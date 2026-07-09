# Phase 0 — Planning

## Principle: alert on symptoms, not causes
We alert on "pods are CrashLoopBackOff" (a symptom a human needs to act
on) rather than every individual container restart (a cause that's often
self-healing and not actionable). This avoids alert fatigue — the single
biggest reason real on-call teams start ignoring alerts entirely.

## What we alert on (and why each one is actionable)
| Alert | Why it's actionable, not noisy |
|---|---|
| Node NotReady > 5 min | A transient blip self-heals in seconds; 5 min means it's a real problem |
| Container OOMKilled (rate > 0 over 15 min) | Indicates a resource limit that's actually wrong, not a one-off spike |
| CrashLoopBackOff (restarts > 5 in 10 min) | Distinguishes a genuinely broken deployment from a normal single restart |
| PVC > 85% full | Gives lead time to act before it hits 100% and writes start failing |
| TLS cert expiry < 14 days | Actionable lead time for a renewal, not a same-day fire drill |

## What we deliberately do NOT alert on
- Individual pod restarts (too noisy, often expected during rolling
  updates)
- CPU/memory usage in isolation without a corresponding OOMKill or
  throttling event (usage alone isn't a problem; sustained throttling is)
