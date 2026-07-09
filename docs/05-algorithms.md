# Algorithms — Alert Grouping & Deduplication

## Problem
If 3 pods in the same namespace CrashLoopBackOff simultaneously (e.g. a
bad deploy), naive alerting fires 3 separate pages — the on-call engineer
gets flooded and can't immediately tell it's one root cause.

## Alertmanager's grouping algorithm (pseudocode)
```
function groupAndRoute(firingAlerts, groupBy, groupWait, groupInterval, repeatInterval):
    groups = {}
    for alert in firingAlerts:
        key = tuple(alert.labels[k] for k in groupBy)   # e.g. (alertname, namespace)
        groups.setdefault(key, []).append(alert)

    for key, alertsInGroup in groups.items():
        if isNewGroup(key):
            wait(groupWait)                # batch window: catch near-simultaneous alerts
            sendNotification(alertsInGroup)  # ONE notification for all of them
            markGroupNotified(key, now())
        elif newAlertsAddedToExistingGroup(key):
            if timeSinceLastNotification(key) >= groupInterval:
                sendNotification(alertsInGroup)  # updated notification, still one message
        elif timeSinceLastNotification(key) >= repeatInterval:
            sendNotification(alertsInGroup)      # still firing, remind (still grouped)
```

## Why our config (`helm/values.yaml`) sets `group_by: ["alertname", "namespace"]`
This means the 3-simultaneous-CrashLoopBackOff scenario above produces
**one** notification listing all 3 pods, not 3 separate pages — the
on-call engineer immediately sees "this is namespace-wide," which is the
correct framing for "check the last deploy," not "check pod 1, then pod
2, then pod 3" as if they were unrelated.

## Severity-based routing
The `critical` route has a shorter `repeat_interval` (1h vs. 4h default)
— critical issues get re-paged more frequently until acknowledged/resolved,
while warnings don't need to nag as often.
