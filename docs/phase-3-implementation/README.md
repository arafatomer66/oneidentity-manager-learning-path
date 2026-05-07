# Phase 3 — Implementation

> **Goal**: Connect a target system, sync identities, build roles, expose access via the IT Shop, govern it with attestation and compliance, and report on it. This is the meat of `IM-IC`.

**Audience**: Implementers, consultants, ops admins.
**Time**: 3–4 weeks part-time.
**Maps to**: `IM-BSC`, `IM-CBS`, `IM-SEC`, `IM-ROL`, `IM-BIT`, `IM-BCA`, `IM-BRP`, `IM-BFP`.

## Learning objectives

- Connect Active Directory and synchronize objects in.
- Provision a new identity into AD end-to-end.
- Configure framework security (application roles, permissions).
- Model business / system / application **roles**.
- Stand up the **IT Shop** with a multi-stage approval policy.
- Build a **compliance rule** and run an **attestation** campaign.
- Author and subscribe to a **report**.
- Build a custom **fulfillment process**.

## Modules

| # | Module | Topic | Course |
| - | ------ | ----- | ------ |
| 1 | [Synchronization Configuration](01-synchronization.md) | Sync engine, Sync Editor, provisioning vs sync | `IM-BSC` |
| 2 | [Connecting Target Systems](02-target-systems.md) | AD as the worked example, generic UNS targets | `IM-CBS` |
| 3 | [Framework Security](03-framework-security.md) | Permission groups, application roles, password policies | `IM-SEC` |
| 4 | [Roles](04-roles.md) | Business / system / application roles | `IM-ROL` |
| 5 | [IT Shop & Approval](05-it-shop.md) | Shop structure, products, approval workflows | `IM-BIT` |
| 6 | [Compliance & Attestation](06-compliance-attestation.md) | SoD rules, attestation campaigns, mitigations | `IM-BCA` |
| 7 | [Reporting](07-reporting.md) | Report subscriptions, statistics, custom reports | `IM-BRP` |
| 8 | [Fulfillment Processes](08-fulfillment.md) | Process Editor, monitoring, custom processes | `IM-BFP` |

## Phase 3 architecture mental model

```mermaid
flowchart LR
    HR[(HR<br/>authoritative)] -->|sync| IM[(IM DB)]
    IM -->|provision| AD[(AD)]
    Portal[Web Portal] --> IM
    User((User)) -->|request| Portal
    Approver((Approver)) -->|approve| Portal
    IM -->|enforces| Compliance[Compliance Rules]
    IM -->|schedules| Attest[Attestation]
    IM -->|emits| Reports[Reports]
```

## Lab matrix

| Lab | Covers module |
| --- | ------------- |
| [Lab 03 — Import Authoritative Resources](../../labs/lab-03-import-authoritative.md) | `IM-BSC` |
| [Lab 04 — Connect Basic Target System](../../labs/lab-04-connect-target.md) | `IM-CBS` |
| [Lab 02 — Add Permission and Application Role](../../labs/lab-02-add-permission.md) | `IM-SEC` |
| [Lab 05 — Shop Configuration](../../labs/lab-05-it-shop.md) | `IM-BIT` |
| [Lab 06 — Preventive & Detective Compliance](../../labs/lab-06-compliance.md) | `IM-BCA` |
| [Lab 09 — Create a Fulfillment Process](../../labs/lab-09-fulfillment.md) | `IM-BFP` |

## Exit criteria

- [ ] You can sync HR data in and AD data both ways.
- [ ] A new identity in HR auto-provisions into AD with the correct group memberships.
- [ ] A user can request a "VPN access" product through the IT Shop and get it approved.
- [ ] A compliance rule fires when someone has both `Cashier` and `Auditor` roles.
- [ ] You can run an ad-hoc attestation on AD admin group membership.

## Next

→ [Phase 4 — Customization](../phase-4-customization/)
