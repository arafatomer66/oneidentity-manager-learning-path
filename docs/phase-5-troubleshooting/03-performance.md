# 5.3 — Performance Tuning

Performance issues in IM divide into three regions:

```mermaid
flowchart LR
    A[Front-end<br/>'pages slow'] --> B[App-tier]
    B --> C[DB-tier<br/>'queries slow']
    B --> D[DBQueue<br/>'calc slow']
    D --> E[Job throughput<br/>'provisioning slow']
```

Diagnose by region, then fix at the layer.

## Front-end / app tier

- **API Server response times** — enable per-endpoint timing, find the slow ones.
- **Connection pooling** — the API Server reuses DB connections; check pool sizing.
- **Browser console** — sometimes "slow page" is just a chatty Angular component making 300 small REST calls. Profile in Chrome DevTools.

## SQL Server

The most common bottleneck. Quick wins:

- **CPU & memory:** size to recommendations (Phase 4.5).
- **tempdb:** multiple equally-sized data files on fast storage. IM stresses tempdb hard.
- **MAXDOP:** for SQL 2019+, IM works fine with default; explicit `MAXDOP = 4` is safe.
- **Index maintenance:** Manager → Operations → Maintenance jobs. Run nightly.
- **Statistics:** auto-update is on by default. Don't turn off.
- **Long-running queries:** use `sp_BlitzFirst` or Activity Monitor to find them. Most are DBQueue tasks — see below.

## DBQueue

If the queue grows monotonically, the Processor isn't keeping up.

| Lever | When to use |
| ----- | ----------- |
| **Increase Processor threads** | DBQueue Processor default is 4; bump to 8 / 12 on big DBs. |
| **Subqueue separation** | Push low-priority calcs (cleanup, statistics) to a slower subqueue so prioritized work flows. |
| **Find the heavy task** | Top 10 by frequency × duration. Often a custom template that does too much work. |
| **Audit cascading recalcs** | A schema change can re-fire calculation across millions of rows. Run during a window, not 9am Monday. |

### Find the offenders

```sql
SELECT TOP 25
    TaskName,
    COUNT(*) AS cnt,
    AVG(DATEDIFF(ms, XDateInserted, XDateUpdated)) AS avg_ms,
    SUM(DATEDIFF(ms, XDateInserted, XDateUpdated)) AS total_ms
FROM DialogDBQueueDoneHistory  -- name varies by version
WHERE XDateInserted > DATEADD(hour, -24, GETUTCDATE())
GROUP BY TaskName
ORDER BY total_ms DESC;
```

Tasks with high `total_ms` are where to spend optimization effort.

## Job throughput

If targets are getting updated slowly:

- **More Job Servers** with the right server function.
- **Reduce per-step pre/post-script work** — they run for every job.
- **Connector batching** — Azure AD, in particular, performs much better with batch endpoints.
- **Network**: a Job Server in a different VLAN to AD doing 200ms round-trips is a death sentence at scale.

## Sync-specific

- **Read batch size** & **write batch size** in the sync project's connection settings — defaults are conservative.
- **Filters** — never sync more than you need. A daily delta on a million-user target is fine; full sync is a weekend job.
- **Schedule overlap** — don't have AD sync and AAD sync collide on the same Job Server.

## Memory leaks (rare but real)

- API Server bloat after long uptime → schedule a nightly recycle.
- Job Service occasionally hits .NET GC contention → recycle weekly.
- These are bandages — if it's not a vendor patch, file a support case.

## Capacity-planning rule

Watch over a quarter:

- DBQueue 95th-percentile depth.
- DialogJournal growth rate.
- JobQueue depth at midnight.
- SQL CPU 95th percentile.

Project them forward against the user-growth curve. When any line will cross a threshold within 6 months, plan an upgrade or scale-out **before** it does.

## Next

→ [Phase 6 — Web Development](../phase-6-web-development/)
