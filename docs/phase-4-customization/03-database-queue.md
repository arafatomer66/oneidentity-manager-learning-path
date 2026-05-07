# 4.3 — Database Calculation & DBQueue (`IM-DBQ`)

> Course module **IM-DBQ — Database Calculation and Processing**.
> Topics: Purpose and meaning of the DBQueue • Structure and main function of the DBQueue Processor • Troubleshooting.

## What's the DBQueue?

The **DBQueue** is an in-database work list. Whenever an event in IM requires recalculation — role membership, inheritance, template, compliance check — IM doesn't do it inline. It enqueues a task into `DialogDBQueue`, and the **DBQueue Processor** picks it up later.

```mermaid
flowchart LR
    Event[INSERT / UPDATE event] -->|trigger| Q[(DialogDBQueue)]
    Q -->|polls| DBQ[DBQueue Processor]
    DBQ -->|executes calc| DB[(IM DB)]
    DB -->|may enqueue more| Q
```

Why? Because a single change can cascade into thousands of dependent calculations. If it all ran inline, every UI click would freeze for minutes.

## Anatomy of a queue task

Each row in `DialogDBQueue` has:

- **TaskName** — what to compute (e.g. `QER-K-PersonInOrg-Calc`).
- **Object reference** — the row this task is about.
- **Queue order** — priority.
- **Subqueue** — different "lanes" so high-prio tasks don't get stuck behind bulk recalcs.
- **Status** — pending / running / completed / failed.

## Common task types

| TaskName prefix | What it does |
| --------------- | ------------ |
| `QBM-K-*` | Base recalcs (templates, format scripts) |
| `QER-K-*` | Entitlement recalcs (role membership, inheritance) |
| `*-Calc` | Recompute derived values |
| `*-Provision` | Hand off to Job Service for target write |
| `Cleanup-*` | Periodic housekeeping |

## DBQueue Processor

A separate process (or a thread inside the Job Service in single-server installs) that:

1. Polls the queue.
2. Marks the next task running.
3. Runs the SQL stored proc / .NET handler.
4. Marks it complete (or failed with retry counter).
5. May enqueue follow-on tasks.

Throughput depends on SQL Server CPU and RAM. A healthy IM has the queue draining as fast as it fills.

## When the DBQueue grows

```mermaid
flowchart LR
    Healthy[Healthy: 0–500 items]:::ok
    Spike[Spike: 5k–50k after sync]:::warn
    Stuck[Stuck / Frozen: >50k for hours]:::bad

    classDef ok fill:#d4edda,stroke:#155724,color:#000
    classDef warn fill:#fff3cd,stroke:#856404,color:#000
    classDef bad fill:#f8d7da,stroke:#721c24,color:#000
```

Spikes are normal during/after a big sync. Stuck queues mean trouble.

## Monitoring

Open **Designer → Database → DBQueue Info** (or **Manager** → Operations → DBQueue):

- **Queue depth chart** — items by subqueue over time.
- **Top tasks** — most-frequent tasks (often clue to a bad template).
- **Failed tasks** — usually accompany a script error or schema mismatch.
- **Per-task duration** — where the time is going.

## Troubleshooting playbook

| Symptom | Investigate |
| ------- | ----------- |
| Queue grows monotonically | Processor stopped, or SQL CPU pegged. Check service + DB perf. |
| One task stuck running for hours | Probably hit a dead lock or runaway calc — kill it, see what re-enqueues. |
| `DBQueue task failed` floods the log | One bad column / template / script — find the task body, fix or disable. |
| Sync floods the queue | Tighten sync filters; throttle reconciliation; consider a maintenance window. |
| Provisioning lags | Provisioning tasks share the queue infra, but execution is in Job Service. Check there too. |

## Tuning levers

- **DBQueue Processor multi-thread** — set per subqueue in Designer → Configuration parameters.
- **Subqueue assignment** — push lower-prio tasks to a slower subqueue.
- **SQL Server tempdb** — properly sized tempdb is critical (multiple files, on fast storage).
- **Index maintenance** — IM ships standard maintenance plans; run them.

## Relationship to Job Queue

Don't confuse the two:

| | DBQueue | Job Queue |
| --- | ------ | --------- |
| Lives in | DB tables | DB tables (`JobQueue`) |
| Executed by | DBQueue Processor (DB-bound) | Job Service (server-bound) |
| What it does | Internal calculation | External target work |
| Retry semantics | Auto retry up to N | Configurable per process step |

DBQueue → calculates *what* should happen.
Job Queue → makes it happen *out there*.

## Next

→ [4.4 — Transport & Staging](04-transport-staging.md)
