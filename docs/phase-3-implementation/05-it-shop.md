# 3.5 — IT Shop & Approval Processes (`IM-BIT`)

> Course module **IM-BIT**.
> Topics: Compliance • Attestation & Re-certification • Review.
> Labs: Shop Configuration and Administration. Demos: IT Shop Structure Review.

> Note: in the IM-IC outline, `IM-BIT` and `IM-BCA` overlap on compliance/attestation topics — this guide treats `IM-BIT` as the **shop & approval** module and `IM-BCA` (next) as the **compliance & attestation** module.

## What's the IT Shop?

The **shopping cart** for access. End users open the Web Portal, browse a catalog of "products" (entitlements, roles, hardware items, software), add them to a cart, submit. The request runs through an approval workflow and, on approval, the entitlement is provisioned.

```mermaid
flowchart LR
    User((User)) --> Browse[Browse catalog]
    Browse --> Cart[Add to cart]
    Cart --> Submit[Submit request]
    Submit --> WF[Approval Workflow]
    WF --> Manager((Manager))
    Manager -->|approves| Provision[Provision entitlement]
    Manager -->|denies| Notify[Notify requester]
    Provision --> Granted[User has access]
```

## IT Shop structure

```mermaid
flowchart TB
    Root[Shop / Customer Node<br/>'Identity Management']
    Root --> Shelf1[Shelf<br/>'Active Directory Groups']
    Root --> Shelf2[Shelf<br/>'Roles']
    Root --> Shelf3[Shelf<br/>'Software']

    Shelf1 --> P1[Product:<br/>'VPN-Users group']
    Shelf1 --> P2[Product:<br/>'Finance-RW group']
    Shelf2 --> P3[Product:<br/>'Marketing Analyst role']
    Shelf3 --> P4[Product:<br/>'Adobe Creative Cloud']
```

- **Shop**: top-level container.
- **Shelf**: catalog grouping.
- **Product**: an entitlement made requestable (an AD group, a role, a software entry).

A shelf can have **assignment policies** (who can request from it), **approval policies** (how requests are approved), and **service items** (display name, description, image).

## Approval workflows

Approvals are modeled as **approval policies**, each composed of one or more **approval steps**:

```mermaid
flowchart LR
    Step1[Step 1<br/>Manager approval] --> Step2{Step 2<br/>Risk-based}
    Step2 -->|Low risk| Done[Approved]
    Step2 -->|High risk| Step3[Step 3<br/>Compliance Officer]
    Step3 --> Done
```

Each step has:

- **Approver(s)** — manager-of-requester, role-owner, application-role member, or peer.
- **Decision rules** — single-approver / majority / all-must-approve.
- **Escalation** — if not decided in N days, escalate to whom.
- **Reroutability / delegation** — who can hand off.

### Common approver patterns

| Pattern | Use case |
| ------- | -------- |
| Direct manager | Default first step |
| Role owner | Owner of the requested role approves |
| Cost center manager | Finance-impacting items |
| Compliance officer | High-risk or SoD-flagged |
| Self | Trivial / pre-approved items |
| Peer review | Collaborative environments |

## End-to-end request lifecycle

```mermaid
sequenceDiagram
    participant U as Requester
    participant Shop as IT Shop / Portal
    participant DB as IM DB
    participant Mgr as Manager
    participant CMO as Compliance Officer
    participant JS as Job Service
    participant Tgt as Target

    U->>Shop: Add 'Finance-RW' to cart, submit
    Shop->>DB: PersonWantsOrg row created
    DB->>Mgr: pending approval
    Mgr->>DB: approves
    DB->>CMO: high-risk → 2nd step
    CMO->>DB: approves
    DB->>JS: provision entitlement
    JS->>Tgt: add to AD group
    Tgt-->>JS: success
    JS->>DB: write status
    DB->>U: notification 'access granted'
```

## Lab walk-through

> **Lab (`IM-BIT`)**: Shop Configuration and Administration.

1. In Manager → IT Shop → create a new **Shop** `CCC Demo Shop`.
2. Add a **Shelf** `AD Groups`.
3. Add a **Product**: pick an existing AD group (e.g. `VPN-Users`).
4. Set an **approval policy**: one step, manager of requester.
5. Log into Web Portal as a test user → browse the shop → request `VPN-Users`.
6. Log in as their manager → approve.
7. Verify the AD group membership shows up on the test account after the next provisioning cycle.

## Tips

- Don't put every entitlement in the shop. Curate. 200 useful products beats 5,000 noise.
- Use **assignment policies** to gate requestability: e.g. `VPN-Users` only requestable for Person.IsExternal = false.
- **Pre-approval** for trivial items reduces ticket noise — but log every grant for audit.
- Set **validity periods** for time-limited access; IM auto-revokes on expiry.

## Anti-patterns

- Single mega-shelf with everything → users can't find anything.
- Approval policies that always go to one person → escalation hell on vacation.
- Self-approval on anything sensitive → audit finding.

## Next

→ [3.6 — Compliance & Attestation](06-compliance-attestation.md)
