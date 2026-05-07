# 4.5 — Deployment Planning (`IM-DPL`)

> Course module **IM-DPL**.
> Topics: Customer Meeting Preparation • System Requirements and Hardware Sizing • Project Planning and Scoping.
> Labs: Initial Project Meeting and Structure Planning • Hardware Sizing and Project Scoping.

## Why "deployment planning" is its own module

Most failed IGA programs don't fail at sync or scripts. They fail because the *project* was scoped wrong: too ambitious for phase 1, wrong stakeholders bought in, or hardware undersized for go-live.

This module is the consultant's playbook.

## Customer meeting preparation

```mermaid
flowchart LR
    Disc[Discovery]
    Disc --> Stake[Stakeholders<br/>identified]
    Disc --> Scope[Scope<br/>'targets in / out']
    Disc --> Auth[Authoritative source<br/>nailed down]
    Disc --> Win[Quick wins<br/>'first 90 days']
    Win --> Plan[Phased plan]
```

Discovery checklist:

- **Authoritative source** — single source of identity? Multiple? How synced today?
- **Targets** — which systems, in what order, with what risk?
- **Identity types** — employees, contractors, partners, machine identities?
- **Lifecycle events** — joiner / mover / leaver semantics today?
- **Approval governance** — who currently approves what?
- **Compliance drivers** — SOX? GDPR? HIPAA? PCI?
- **Existing IGA** — replacing what?
- **Org constraints** — change-management cadence, freeze windows.

## System requirements

Confirm the foundation early:

| Component | Min spec (lab) | Min spec (small prod, <10k identities) |
| --------- | -------------- | -------------------------------------- |
| SQL Server | Express, 8 GB RAM | Standard, 16 vCPU, 64 GB RAM, SSD |
| Job Server | 4 vCPU, 8 GB | 8 vCPU, 16 GB (one or more) |
| API Server | 4 vCPU, 8 GB | 8 vCPU, 16 GB (HA pair) |
| Admin workstation | 8 GB RAM | 16 GB RAM (Designer is hungry) |
| Network | LAN | Low-latency to targets, segmented |

Storage: dedicate IOPS to SQL data + tempdb. The DBQueue lives or dies on tempdb performance.

## Sizing rule of thumb

Inputs:

- # identities
- # accounts (typically 1.2–3× identities)
- # entitlements (200k–5M typical)
- target sync frequency
- attestation cadence

Outputs (rough):

| # identities | DB | Job servers | API servers |
| ------------ | -- | ----------- | ----------- |
| < 10k | 16-vCPU/64 GB | 1 | 1 |
| 10k–50k | 16-vCPU/96 GB | 2–3 | 2 |
| 50k–250k | 32-vCPU/192 GB | 4–6 | 4 |
| > 250k | engage One Identity sizing services | | |

For real numbers use the **Hardware Sizing** lab in `IM-DPL`, which walks the official sizing calculator.

## Project planning & scoping

A typical IM phase 1 (≈3–4 months):

```mermaid
gantt
    title IM Phase 1 — illustrative
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d
    section Discovery
    Stakeholders & scope        :done, d1, 2026-01-05, 14d
    Architecture sign-off       :done, d2, after d1, 7d
    section Build
    Install + base config       :active, b1, 2026-02-01, 14d
    HR sync + Person model      :b2, after b1, 14d
    AD connector + provisioning :b3, after b2, 21d
    IT Shop + approvals         :b4, after b3, 14d
    section Govern
    Compliance + attestation    :g1, after b4, 14d
    Reports                     :g2, after g1, 7d
    section Cutover
    UAT + bug fixes             :u1, after g2, 14d
    Go-live                     :milestone, m1, 2026-04-15, 0d
```

Phase 2 typically adds: Azure AD, more targets, advanced governance, Web Portal customization.

## Anti-patterns to call out early

- **Too many targets in phase 1.** Pick AD + 1 SaaS. Ship. Then expand.
- **Authoritative source is "spreadsheet from HR."** Force a real integration before phase 1 ends.
- **No executive sponsor.** Approval policies will collapse without one.
- **Skipping attestation in phase 1** to "save time." Compliance will revisit you.
- **Monolithic process design.** Many small processes >> one giant orchestration.

## Outputs of the planning phase

- **Architecture document** (network diagram, server map, account inventory).
- **Sizing & licensing** sheet.
- **Sync project list** with priority and owner.
- **Role model draft** (will iterate forever — don't perfect in planning).
- **Test plan** (UAT scenarios per target).
- **Cutover plan** (data load order, freeze windows, rollback).

## Next

→ [Phase 5 — Troubleshooting](../phase-5-troubleshooting/)
