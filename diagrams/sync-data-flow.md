# Synchronization & Data Flow

## End-to-end identity flow

```mermaid
flowchart LR
    HR[(HR<br/>Workday / SAP HR)] -->|nightly sync<br/>authoritative| IM[(IM DB)]

    IM -->|Account Definition| AD_Acc[ADSAccount]
    IM -->|Account Definition| AAD_Acc[AADUser]
    IM -->|Account Definition| SAP_Acc[SAPUser]

    AD_Acc -->|provisioning job| AD[(Active Directory)]
    AAD_Acc -->|provisioning job| AAD[(Entra ID)]
    SAP_Acc -->|provisioning job| SAP[(SAP)]

    AD -->|reverse sync<br/>changes back| IM
    AAD -->|reverse sync| IM
    SAP -->|reverse sync| IM
```

## Provisioning vs synchronization

```mermaid
flowchart LR
    IM[(IM DB)] -->|Provisioning<br/>desired → actual<br/>triggered by change| Target[(Target)]
    Target -->|Synchronization<br/>actual → IM<br/>scheduled| IM
```

## Joiner / Mover / Leaver

```mermaid
flowchart TB
    HR[HR event] --> Type{Joiner /<br/>Mover /<br/>Leaver?}

    Type -->|Joiner| J1[Create Person in IM] --> J2[Match Account Definitions] --> J3[Create accounts in targets] --> J4[Apply default entitlements] --> J5[Email welcome]
    Type -->|Mover| M1[Update Person attrs] --> M2[Recalc role memberships] --> M3[Add new entitlements] --> M4[Remove now-inappropriate ones]
    Type -->|Leaver| L1[Set Person.IsInActive] --> L2[Disable accounts] --> L3[Remove group memberships] --> L4[Schedule account deletion]
```

## DBQueue lifecycle

```mermaid
sequenceDiagram
    participant Trig as DB Trigger
    participant Q as DialogDBQueue
    participant Proc as DBQueue Processor
    participant DB as IM DB
    participant JQ as JobQueue
    participant JS as Job Service
    participant Tgt as Target

    Note over Trig: User column change in Manager
    Trig->>Q: enqueue 'recalc role memberships'
    Proc->>Q: dequeue task
    Proc->>DB: run calc proc
    DB->>Q: enqueue follow-up: 'provision new entitlement'
    Proc->>Q: dequeue task
    Proc->>JQ: hand off as Job
    JS->>JQ: pull job for my server functions
    JS->>Tgt: connector call
    Tgt-->>JS: success
    JS->>JQ: mark complete
```

## IT Shop request flow

```mermaid
sequenceDiagram
    participant User
    participant Portal
    participant DB
    participant Mgr as Manager
    participant CMO as Compliance Officer
    participant JS as Job Service
    participant AD

    User->>Portal: request 'Finance-RW'
    Portal->>DB: PersonWantsOrg row
    DB->>Mgr: pending step 1
    Mgr->>DB: approve
    DB->>CMO: pending step 2 (high risk)
    CMO->>DB: approve
    DB->>JS: provision entitlement
    JS->>AD: add to group
    AD-->>JS: ok
    JS->>DB: mark complete
    DB->>User: notify granted
```

## Attestation campaign

```mermaid
flowchart LR
    Pol[Attestation Policy] -->|schedule fires| Pop[Compute population]
    Pop -->|N matches| Cases[Create N cases]
    Cases --> Approver
    Approver -->|approve| Keep[Keep access]
    Approver -->|reject| Revoke[Revoke entitlement]
    Approver -->|delegate| Other[Other approver]
    Cases -->|expire after X days| Esc[Escalation]
```
