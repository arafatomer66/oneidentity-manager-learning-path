# 3.7 — Reporting (`IM-BRP`)

> Course module **IM-BRP**.
> Topics: Reporting Capabilities • Report Subscription • Identity Manager Info System (Statistics) • Create a New Simple Report.
> Labs: Report Subscription • Create and Attach Report. Demo: Reporting Feature Walkthrough.

## What ships out of the box

IM has hundreds of built-in reports — privileged access, role memberships, attestation summaries, license usage, etc. Find them in:

- **Manager → Identity Management → Reports** — the report catalog.
- **Web Portal → Reports** — same content, end-user friendly.

## Anatomy of a report

```mermaid
flowchart LR
    Defn[Report Definition<br/>name, parameters] --> Q[Data Source<br/>SQL view or query]
    Q --> Layout[Layout<br/>columns, charts, grouping]
    Layout --> Out[Output formats<br/>PDF / XLSX / HTML / CSV]
    Out --> Sub[Optional Subscription<br/>email on schedule]
```

A report definition lives in the DB (`DialogReport` and friends). It has:

- A **query** (SQL against IM's reporting views).
- **Parameters** the user fills in (e.g. department, date range).
- A **layout** (columns, groups, charts — designed in the Report Editor).
- **Subscriptions** — recurring email.

## Subscriptions

> **Lab (`IM-BRP`)**: Report Subscription.

A subscription = "send report X on schedule Y to recipients Z in format F."

1. Manager → Reports → \[a report\] → Subscriptions → New.
2. Schedule: weekly Monday 8 AM.
3. Recipients: an Application Role like `IT Audit`.
4. Format: PDF.
5. Save. The Job Service picks it up on schedule, runs the report, emails it.

## Statistics — the IM Info System

A separate dashboard mechanism: numeric **statistics** like "open shop requests", "DBQueue depth", "failed jobs in last 24h". These appear as tiles on the Manager home dashboard and in the Web Portal "operations" view.

You can author custom statistics: a SQL query that returns a number, hooked up to a tile with thresholds (green / yellow / red).

## Creating a custom simple report

> **Lab (`IM-BRP`)**: Create and Attach Report.

1. **Designer → Report Editor** → New report.
2. Pick a base view, e.g. `vi_4_Person`.
3. Define parameters: `@Department` (string).
4. Drag columns onto the canvas: `CentralAccount`, `Lastname`, `Firstname`, `Department`.
5. Save under your CCC group.
6. **Database Compile** (otherwise the report won't show in Manager).
7. Open Manager → find the report → run with a department parameter → verify output.
8. **Attach** it to a navigation point (Manager → Settings → Customize navigation).

## Custom report tips

- Use **reporting views** (`vi_*`), not raw tables — they respect security.
- For complex aggregations build a **stored procedure** in CCC and have the report call it.
- Test parameter values for null / empty before letting them hit `WHERE`.
- Keep layout simple — IM's report engine isn't Power BI; nested groups + bar chart is the sweet spot.

## When to escape to a real BI tool

IM's reports are great for governance artifacts. They're *not* great for ad-hoc analytics. If your stakeholders want pivot tables and slicers, **expose a read-only SQL user against `vi_*` views** and let them point Power BI / Tableau at it.

## Next

→ [3.8 — Fulfillment Processes](08-fulfillment.md)
