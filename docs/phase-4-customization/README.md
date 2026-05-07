# Phase 4 — Customization

> **Goal**: Bend IM to your business. Templates, scripts, schema extensions, the DBQueue, and moving changes between environments.

**Audience**: Implementers and architects with Phase 3 under their belt.
**Time**: 2–3 weeks part-time.
**Maps to**: `IM-BTS`, `IM-DSE`, `IM-DBQ`, `IM-TRP`, `IM-DPL`.

## Learning objectives

- Write **templates** that auto-derive column values.
- Author and call **VB.NET scripts** in IM.
- Extend the **schema** safely (CCC pattern).
- Understand the **DBQueue** and how IM "thinks."
- Bundle changes into a **transport** and stage them Dev→Test→Prod.
- Plan a deployment with realistic sizing.

## Modules

| # | Module | Topic | Course |
| - | ------ | ----- | ------ |
| 1 | [Templates & Scripts](01-templates-scripts.md) | Format scripts, templates, VB.NET, System Debugger | `IM-BTS` |
| 2 | [Data Model & Schema Extensions](02-data-model-schema.md) | Schema overview, UNS, schema extensions | `IM-DSE` |
| 3 | [Database Calculation & DBQueue](03-database-queue.md) | DBQueue, Processor, internal calculation | `IM-DBQ` |
| 4 | [Transport & Staging](04-transport-staging.md) | Change labels, transport packages, environments | `IM-TRP` |
| 5 | [Deployment Planning](05-deployment-planning.md) | Sizing, scoping, customer meetings | `IM-DPL` |

## Lab matrix

| Lab | Covers |
| --- | ------ |
| [Lab 07 — System Debugger & Person Export Script](../../labs/lab-07-template-script.md) | `IM-BTS` |
| [Lab 08 — Simple Schema Extension](../../labs/lab-08-schema-ext.md) | `IM-DSE` |

## Exit criteria

- [ ] You can change a template formula and re-run on existing data.
- [ ] You can add a `CCC_*` column to `Person` end-to-end (UI binding included).
- [ ] You can read the DBQueue and explain why it has 1,200 items at midnight.
- [ ] You can build a transport package, import it into a clean DB, and watch it apply.

## Next

→ [Phase 5 — Troubleshooting](../phase-5-troubleshooting/)
