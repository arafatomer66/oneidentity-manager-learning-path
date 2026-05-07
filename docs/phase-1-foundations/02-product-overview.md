# 1.2 — Product Overview (`IM-BOA`)

> Maps to course module **IM-BOA — Identity Manager Overview & Architecture**.
> Topics: About One Identity • One Identity Framework • Solution Framework of Identity Manager • Core Business Feature Overview • Technical Details.

## What does IM actually do?

Think of IM as a **traffic-control tower** between your identities and every system they need access to.

```mermaid
flowchart LR
    HR[HR System<br/>Workday / SAP HR<br/><i>authoritative source</i>] -->|nightly import| IM[(Identity Manager<br/>SQL Server DB)]

    IM -->|sync + provision| AD[Active Directory]
    IM -->|sync + provision| AAD[Azure AD / Entra]
    IM -->|sync + provision| SAP[SAP]
    IM -->|sync + provision| LDAP[LDAP]
    IM -->|sync + provision| Custom[Custom Apps<br/>via SCIM/REST/UNS]

    User((End User)) -->|requests access| Portal[Web Portal]
    Portal --> IM
    Manager_UI((Manager)) -->|approves| Portal
    Auditor((Auditor)) -->|attests / reports| Portal
```

The flow:

1. **HR is the authoritative source** of who exists. New hire in Workday → IM creates an Identity.
2. IM applies **rules** (department, location, job code) to compute what that identity should have.
3. IM **provisions** accounts and entitlements out to every connected target.
4. End users use the **Web Portal** to request additional access ("IT Shop").
5. Managers **approve**. Compliance **rules** block bad combos. Auditors **attest** quarterly.
6. When someone leaves HR, IM **deprovisions** everywhere — same day, no orphans.

## The "Solution Framework"

One Identity calls IM a *solution framework*, not just a product. That distinction matters: you don't install it and turn it on. You **configure** it (in-product settings) and **customize** it (your own templates, scripts, schema extensions, processes).

The Implementation Certification course is built around teaching the difference — see [Phase 2, module IM-BCO](../phase-2-installation/03-configuration-vs-customizing.md).

## Core business features

| Feature | What it does | Course module |
| ------- | ------------ | ------------- |
| **Identity lifecycle** | Joiner / Mover / Leaver automation | `IM-BSC`, `IM-CBS` |
| **Access request (IT Shop)** | Self-service shopping cart for entitlements | `IM-BIT` |
| **Approval workflows** | Multi-step approvals with delegations | `IM-BIT` |
| **Attestation / re-certification** | Periodic access review campaigns | `IM-BCA` |
| **Compliance rules / SoD** | Block forbidden access combinations | `IM-BCA` |
| **Roles & RBAC** | Business / system / application roles | `IM-ROL` |
| **Reporting & subscriptions** | Email scheduled reports to stakeholders | `IM-BRP` |
| **Connectors** | Out-of-box for AD, AAD, SAP, LDAP, Exchange, SharePoint, Notes, ServiceNow, … | `IM-CBS` |
| **Web Portal & API Server** | Angular self-service UI + REST API | `IM-WPD`, `IM-APD` |

## Editions and modules

IM ships in editions that bundle different modules. You'll see module codes everywhere in the schema and config:

| Module | Code | Purpose |
| ------ | ---- | ------- |
| Base / Framework | **QBM** | Core platform — everyone has this |
| Entitlements | **QER** | Identities, roles, IT Shop, attestation |
| Active Directory | **TSB / ADS** | AD connector + schema |
| Azure AD | **AAD / AOB** | Microsoft Entra connector |
| SAP R/3 | **SAP** | SAP ERP connector |
| LDAP | **LDP** | Generic LDAP |
| Application Governance | **APC** | Application-centric governance |
| Cloud Systems | **CSM** | Cloud target abstraction |
| Customer customizations | **CCC** | Where YOUR custom code lives |

Knowing what's QBM vs QER vs CCC matters when you're navigating the schema in the Designer.

## Versions

- **8.x** — long-lived family (8.0 → 8.2). Many production deployments still here.
- **9.x** — current major (9.0, 9.1, 9.2…). Web Portal modernized to Angular, API Server matured.
- This learning path is **9.x-first**, with 8.x callouts where behavior differs significantly.

## Recap

- IM = IGA platform that connects identities → targets via a central SQL DB.
- It is configured + customized, not installed-and-done.
- The schema is divided into modules (QBM, QER, target-specific, CCC).
- The Web Portal (Angular) is the user-facing surface; admins use thick clients.

## Next

→ [1.3 — Architecture Deep Dive](03-architecture-deep-dive.md)
