# Phase 1 — Foundations

> **Goal**: Understand what Identity Manager *is*, why companies buy it, and how its parts fit together. No installation yet.

**Audience**: Everyone — execs, managers, developers, admins.
**Time**: ~1 week part-time.
**Maps to**: `IM-BOA` (Overview & Architecture), Basic Bundle item 1.

## Learning objectives

By the end of this phase you can:

- Explain **IGA vs IAM vs SSO vs PAM** in one sentence each.
- Name the **five layers** of the IM architecture and what each one does.
- Read a high-level architecture diagram and identify each component.
- Articulate what makes IM different from other IGA products (SailPoint, Saviynt, Omada).

## Modules

| # | Module | Topic |
| - | ------ | ----- |
| 1 | [IGA Fundamentals](01-iga-fundamentals.md) | Why this product category exists |
| 2 | [Product Overview](02-product-overview.md) | What IM does end-to-end (`IM-BOA`) |
| 3 | [Architecture Deep Dive](03-architecture-deep-dive.md) | Components, data flow, deployment topology |

## High-level architecture (preview)

```mermaid
flowchart TB
    subgraph Users["End Users"]
      EU[Web Portal<br/>Angular]
      AD_Tools[Admin Tools<br/>Manager / Designer / Sync Editor]
    end

    subgraph Core["IM Core"]
      API[API Server<br/>REST]
      DB[(SQL Server<br/>IM Database)]
      JS[Job Service<br/>process engine]
      DBQ[DBQueue<br/>Processor]
    end

    subgraph Targets["Target Systems"]
      ADt[Active Directory]
      AAD[Azure AD / Entra ID]
      SAP[SAP]
      LDAP[LDAP / Other]
    end

    EU --> API
    AD_Tools --> DB
    API --> DB
    DBQ --> DB
    JS --> DB
    JS <--> ADt
    JS <--> AAD
    JS <--> SAP
    JS <--> LDAP
```

Don't worry if some boxes are unfamiliar — Phase 1 is exactly when you learn what each one does.

## Exit criteria

You're ready for Phase 2 when you can:

- [ ] Draw the diagram above from memory.
- [ ] Explain to a non-technical colleague what IM does in 90 seconds.
- [ ] Distinguish "synchronization" from "provisioning."

## Next

→ [Phase 2 — Installation](../phase-2-installation/)
