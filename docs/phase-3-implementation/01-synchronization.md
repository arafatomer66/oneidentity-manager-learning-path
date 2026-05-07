# 3.1 — Synchronization Configuration (`IM-BSC`)

> Course module **IM-BSC**.
> Topics: Provisioning vs Synchronization (Interface vs Connector) • Connector and Connected System Module • Interface Development • Synchronization Engine and Synchronization Editor • Provisioning.
> Labs: Import of Authoritative Resources. Demos: Target System Sync Configuration • IT-Operation-Data walkthrough • Account Definitions.

## The two-direction problem

```mermaid
flowchart LR
    IM[(IM DB)] -->|Provisioning<br/>desired → actual| Target[(Target System)]
    Target -->|Synchronization<br/>actual → IM| IM
```

| | Synchronization | Provisioning |
| --- | --------------- | ------------ |
| Direction | Target → IM | IM → Target |
| Triggered by | Schedule | Object change in IM |
| Goal | Reflect reality | Apply intent |
| Tool | Sync Editor projects | Job Service processes |

A **sync project** in Sync Editor handles both — it's the same object map, used both ways.

## Connector vs Interface

- **Connector** = the .NET class that speaks the target's protocol (LDAPS, SAP RFC, REST). Vendor-supplied for AD/AAD/SAP/etc.
- **Interface** (also called "synchronization interface") = the *configuration* of which target objects map to which IM objects, with what filters and attribute mappings.

You don't write connectors (usually). You **configure interfaces** in Sync Editor.

## Synchronization Engine

The component inside the Job Service that runs sync projects. It:

1. Loads the sync project from the DB.
2. Reads from the target system (full or delta).
3. Compares against IM's current state.
4. Generates **sync workflow steps** (insert / update / delete).
5. Executes them, respecting **revision numbers** for incremental sync.

```mermaid
sequenceDiagram
    participant Sched as Scheduler
    participant JS as Job Service
    participant Eng as Sync Engine
    participant Tgt as Target
    participant DB as IM DB

    Sched->>JS: time-triggered start
    JS->>Eng: load sync project X
    Eng->>Tgt: read changed objects since revision N
    Tgt-->>Eng: 1,200 changed users
    Eng->>DB: read corresponding IM objects
    Eng->>Eng: compute insert/update/delete deltas
    Eng->>DB: apply deltas in transactions
    Eng->>DB: write new revision number N+1
    Eng-->>JS: sync log
```

## The Sync Editor — at a glance

```mermaid
flowchart TB
    Proj[Sync Project] --> SC[System Connection<br/>'how to reach AD']
    Proj --> SS[Schema Class<br/>'AD User']
    Proj --> M[Mapping<br/>'AD User ↔ IM ADSAccount']
    Proj --> WF[Workflow<br/>'sync direction & order']
    Proj --> Schd[Schedule<br/>'every 4 hours']
```

You configure each block, then run a **simulation** before turning the project loose on real data. The simulation shows you exactly what would change without writing anything.

## Authoritative vs Connected systems

- **Authoritative source** — the system that *creates* identities. Almost always HR (Workday, SAP HR, custom). One per identity type.
- **Connected target** — receives provisioned accounts (AD, AAD, SAP, Salesforce, …).

> **Lab (`IM-BSC`):** *Import of Authoritative Resources* — set up a sync project that imports `Person` records from a CSV (simulating HR).

## Account Definitions

The bridge between an Identity and the accounts it should own.

```mermaid
flowchart LR
    P[Person] -->|has| AD_AccDef[Account Definition<br/>'AD: Default']
    AD_AccDef -->|generates| ADSAccount[ADSAccount<br/>provisioned to AD]
```

An Account Definition says: "every Person in scope X should get this kind of account in this target with these naming rules and these initial group memberships."

Templates inside the Account Definition derive the username, OU, mailbox database, etc.

## IT operating data

Each Account Definition references **IT operating data** — environment-specific settings (which OU, which Exchange DB, which UPN suffix). You author these once per target and reuse.

## Provisioning back to the target

When an Identity in IM gets a new role → IM computes the new entitlements → marks the entitlement assignment for provisioning → the Job Service picks it up → the connector pushes it.

## Common sync gotchas

| Symptom | Likely cause |
| ------- | ------------ |
| Sync runs forever, no changes | Filter too narrow; or revision tracking corrupted — reset it. |
| Duplicate accounts | Match condition between AD User and ADSAccount is wrong. Check on `objectGUID`, not name. |
| Object deletes you didn't expect | Workflow has "delete missing objects" enabled and the source filter changed. **Run simulation first, always.** |
| Sync fails on a few objects | Look at the sync log for the per-object exception — usually mandatory attribute missing. |

## Next

→ [3.2 — Connecting Target Systems](02-target-systems.md)
