# Phase 5 — Troubleshooting

> **Goal**: Diagnose IM problems quickly. Read the right log, drain a stuck queue, debug a sync, fix performance.

**Audience**: Operations admins, on-call engineers, anyone owning prod.
**Time**: ~1 week (and a lifetime).
**Maps to**: Identity Manager Troubleshooting course (in all three official bundles), and complements `IM-DBQ`.

## Learning objectives

- Locate every log IM produces and know what each is good for.
- Read a frozen Job and turn it back into a running one.
- Debug a sync project that "did nothing" or "did too much."
- Profile DBQueue depth and find the offending task.
- Recognize the top 10 production patterns and have a fix recipe for each.

## Modules

| # | Module | Topic |
| - | ------ | ----- |
| 1 | [Logs & Job Queue Debugging](01-logs-and-job-queue.md) | Where logs live, how to read them, how to clear frozen jobs |
| 2 | [Sync Debugging](02-sync-debug.md) | Sync logs, dry runs, schema drift |
| 3 | [Performance Tuning](03-performance.md) | DBQueue, SQL, Job throughput |

## "If it's broken, look here first" cheat sheet

```mermaid
flowchart LR
    Symptom[Symptom] --> A{Where?}
    A -->|Front-end UI| L1[App Server log<br/>API Server log]
    A -->|Provisioning failed| L2[JobService.log<br/>+ JobQueue]
    A -->|Calc not happening| L3[DBQueue Info<br/>+ DBQueue Processor log]
    A -->|Sync wrong| L4[Sync Editor → Sync log<br/>or DialogJournal]
    A -->|Permission error| L5[DialogJournal<br/>+ Authentication module log]
```

## Top 10 production patterns

| # | Pattern | Quick fix |
| - | ------- | --------- |
| 1 | Job stuck in `Frozen` | JobQueue → right-click → retry. If recurring, fix root cause. |
| 2 | DBQueue depth climbing forever | DBQueue Processor stopped or SQL CPU pegged. |
| 3 | Web Portal 500 | API Server logs → connection string / cert / token. |
| 4 | Sync wiped a target group | Workflow had "delete missing" + filter changed. Restore from target backup. |
| 5 | New person not provisioned | Account Definition didn't match — check assignment rule. |
| 6 | Attestation cases didn't fire | Schedule disabled, or population query returned 0. |
| 7 | Compliance rule not flagging | DBQueue task `QER-K-Compliance-Calc` failing — see logs. |
| 8 | Report subscription not arriving | Mail server function not assigned to the right Job Server. |
| 9 | After upgrade, custom column gone | Customization wasn't in CCC, vendor migration overwrote. Fix: reapply in CCC. |
| 10 | Manager hangs opening Person | Form has a bad expression — Designer log will show it. |

## Exit criteria

- [ ] Given a frozen job in lab, you can identify the failing step and fix it.
- [ ] Given a "queue depth growing" symptom, you can name 3 likely causes.
- [ ] You know which log file to open for each of the symptoms above without looking it up.

## Next

→ [Phase 6 — Web Development](../phase-6-web-development/)
