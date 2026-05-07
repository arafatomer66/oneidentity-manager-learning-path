# 5.2 — Sync Debugging

Synchronization is the layer that goes wrong most theatrically — sometimes silently, sometimes dramatically (e.g. wiping a target group). This module is about diagnosing and surviving sync issues.

## The Sync log

Every sync run writes a detailed log:

- **Sync Editor → Synchronization log overview** — last N runs, drill into per-object events.
- Or in the DB: `DPRSyncLog`, `DPRSyncLogEntry`.

A sync log has three sections:

```mermaid
flowchart TB
    R[Run summary<br/>start/end/duration/changes] --> O[Per-object events<br/>insert/update/delete with diffs]
    O --> Errors[Errors & warnings<br/>per object]
```

## The "did nothing" sync

Symptoms: schedule fired, log shows 0 changes, but you *know* the target changed.

| Likely cause | Check |
| ------------ | ----- |
| Filter excludes new objects | Connection settings → `Filter expression`. Test in Sync Editor's preview. |
| Revision cursor stuck | Connection → `Revision properties`. Reset to a known older value, re-run. |
| Wrong workflow direction | Workflow set to "from IM to target" only — flip or add inverse. |
| Connector cached metadata | Sync Editor → Connection → "Reload schema." |

## The "did too much" sync

Symptoms: a load of unintended deletes / updates.

> **Stop the sync immediately if it's mid-run** by pausing the schedule and freezing all related jobs. Then audit.

| Likely cause | Check |
| ------------ | ----- |
| Workflow has "delete missing" + filter changed | Compare current and previous filters. |
| Mapping wrote a wrong attribute | Check the mapping for the affected attribute; was it edited recently? |
| Match condition rewritten | Wrong key collision is creating duplicate accounts; check matching attributes. |
| Source authoritative dataset truncated | The HR import wiped half the file → IM thinks half left. Investigate source first. |

**Recovery**: every IM target has audit data; many target systems have soft-delete or recycle bins. Restore from those before redoing sync. Don't re-run sync as a "fix" until you understand what happened.

## Always simulate

Sync Editor → **Simulate** a workflow. It produces the same change list without writing. Make this a habit before any non-trivial run.

## Schema drift

Target systems evolve. AD adds an attribute, SAP changes a role definition. The sync project's cached schema falls behind.

- Sync Editor → Connection → **Reload schema**.
- Compare against the current mapping; new attributes might need to be added if you're using them.

## Per-object debugging

When one object out of 50,000 fails:

1. Sync log → filter by the target ident.
2. Find the failing operation (e.g. `Update ADSAccount`).
3. Read the exception (often a constraint violation or null on a NOT NULL column).
4. Open the object in Object Browser; manually fix or re-derive.
5. Re-run the sync (it will pick up just the failed object via revision tracking).

## Connector-specific gotchas

| Connector | Common pitfall |
| --------- | -------------- |
| **AD** | DC chosen at random — always pin to a specific RWDC for sync stability. |
| **Azure AD** | Throttling. Use multiple credentials & batches for >50k users. |
| **SAP** | Code page mismatches in non-Latin names — set Unicode RFC. |
| **LDAP** | Some directories return paged results inconsistently — set explicit page size. |
| **CSV / UNS** | A blank cell vs a cell containing literal "" — Excel strips quotes, leading to "delete missing" surprises. |

## Two questions to always ask after a bad sync

1. **What was the source of the bad data?** (Don't fix in IM what should be fixed upstream.)
2. **What guardrail would have caught it?** (Filter, count threshold, mandatory simulation, change-window restriction.)

Add the guardrail. The next bad sync has a different shape; the discipline is what compounds.

## Next

→ [5.3 — Performance Tuning](03-performance.md)
