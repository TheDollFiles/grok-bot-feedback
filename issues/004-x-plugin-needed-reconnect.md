# 004: X connection silently needed a reconnect

- **Date:** Dec 2, 2026
- **Environment:** Grok Bot with the X plugin, running a scheduled daily routine that reads the brand account's follower list.
- **Surface:** X plugin connection
- **Severity:** Low to Medium
- **Evidence strength:** Thin but dated. The daily analytics log for Dec 2 reads "follower list unavailable (X plugin needs reconnect), no snapshot saved". The error text itself wasn't saved. The next day's run worked again.

## Steps to reproduce
1. Keep an X plugin connection in place for scheduled daily jobs.
2. Run a routine that reads the follower list.
3. Observe a day when the connection has silently expired or needs reconnecting.

This is opportunistic rather than on-demand. The Dec 2 log is the known instance.

## Expected
The connection stays valid, or the owner gets an obvious reconnect prompt before scheduled jobs depend on it.

## Observed
The routine ran, couldn't read the list, and that day's follower snapshot was lost. The next day's run worked again (Dec 3 log line: "list length 49 matches").

## Impact
A gap in the daily follower record. For a small account tracking every single follow, a missing day matters.

## Workaround
Reconnect when prompted. Compare against the previous snapshot the next day.

## Suggested fix
Run a health check before scheduled runs and send one clear "reconnect X" notice to the owner, instead of a failure buried inside a report.
