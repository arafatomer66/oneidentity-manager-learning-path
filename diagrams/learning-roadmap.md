# Learning Roadmap

The full journey, phase by phase, with topics and labs.

```mermaid
flowchart TB
    Start([Start]) --> P1

    subgraph P1["Phase 1 — Foundations"]
      direction TB
      P1A[1.1 IGA Fundamentals]
      P1B[1.2 Product Overview<br/>IM-BOA]
      P1C[1.3 Architecture Deep Dive]
      P1A --> P1B --> P1C
    end

    P1 --> P2

    subgraph P2["Phase 2 — Installation"]
      direction TB
      P2A[2.1 Install & Configure<br/>IM-INS]
      P2B[2.2 Deployment Structure<br/>IM-BDS]
      P2C[2.3 Configuration vs Customizing<br/>IM-BCO]
      P2A --> P2B --> P2C
    end

    P2 --> P3

    subgraph P3["Phase 3 — Implementation"]
      direction TB
      P3A[3.1 Synchronization<br/>IM-BSC]
      P3B[3.2 Target Systems<br/>IM-CBS]
      P3C[3.3 Framework Security<br/>IM-SEC]
      P3D[3.4 Roles<br/>IM-ROL]
      P3E[3.5 IT Shop & Approval<br/>IM-BIT]
      P3F[3.6 Compliance & Attestation<br/>IM-BCA]
      P3G[3.7 Reporting<br/>IM-BRP]
      P3H[3.8 Fulfillment<br/>IM-BFP]
      P3A --> P3B --> P3C --> P3D --> P3E --> P3F --> P3G --> P3H
    end

    P3 --> P4

    subgraph P4["Phase 4 — Customization"]
      direction TB
      P4A[4.1 Templates & Scripts<br/>IM-BTS]
      P4B[4.2 Schema Extensions<br/>IM-DSE]
      P4C[4.3 DBQueue<br/>IM-DBQ]
      P4D[4.4 Transport & Staging<br/>IM-TRP]
      P4E[4.5 Deployment Planning<br/>IM-DPL]
      P4A --> P4B --> P4C --> P4D --> P4E
    end

    P4 --> P5

    subgraph P5["Phase 5 — Troubleshooting"]
      direction TB
      P5A[5.1 Logs & Job Queue]
      P5B[5.2 Sync Debug]
      P5C[5.3 Performance]
      P5A --> P5B --> P5C
    end

    P5 --> P6

    subgraph P6["Phase 6 — Web Development"]
      direction TB
      P6A[6.1 Portal Basics<br/>IM-WPD]
      P6B[6.2 API Server]
      P6C[6.3 Portal Advanced<br/>IM-APD]
      P6D[6.4 Standalone Apps]
      P6A --> P6B --> P6C --> P6D
    end

    P6 --> Cert([Certification:<br/>IM-IC + IM-WD])
```

## Mapped to official bundles

```mermaid
flowchart LR
    subgraph Basic["Basic Training Bundle"]
      B1[IM Overview & Architecture]
      B2[Intro to IM Basics]
      B3[IM Troubleshooting]
    end

    subgraph Pro["Professional Bundle"]
      Pro1[IM Overview]
      Pro2[Intro to IM]
      Pro3[Troubleshooting]
      Pro4[On-site Customer Specific]
    end

    subgraph Adv["Advanced Concepts Bundle"]
      A1[IM Overview]
      A2[Intro to IM]
      A3[IM Implementation Certification<br/>#IM-IC]
      A4[Troubleshooting]
      A5[On-site Customer Specific]
      A6[Web Portal Development<br/>#IM-WD]
    end

    Basic -.- Pro -.- Adv
```

## Time budget (self-paced)

```mermaid
gantt
    title Self-paced study, 8 hrs/week
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Foundations
    Phase 1                :p1, 2026-01-01, 7d
    Phase 2                :p2, after p1, 7d
    section Implementation
    Phase 3                :p3, after p2, 28d
    Phase 4                :p4, after p3, 21d
    section Operations
    Phase 5                :p5, after p4, 7d
    section Web
    Phase 6                :p6, after p5, 28d
```
