# 1.3 — Architecture Deep Dive

> Builds on `IM-BOA` and overlaps with `IM-BDS` (Deployment Structure) which Phase 2 returns to in detail.

## The five layers

```mermaid
flowchart TB
    subgraph L5["Layer 5: Clients"]
      MGR[Manager]
      DSG[Designer]
      SE[Sync Editor]
      LM[Launchpad]
      OB[Object Browser]
    end

    subgraph L4["Layer 4: Web Front-ends"]
      WP[Web Portal<br/>Angular]
      OWP[Operations Support Portal]
      PWD[Password Reset Portal]
    end

    subgraph L3["Layer 3: Application Services"]
      API[API Server<br/>RESTful]
      IIS[Web Application<br/>IIS / Kestrel]
    end

    subgraph L2["Layer 2: Engine"]
      JS[Job Service<br/>Job Server]
      DBQ[DBQueue Processor]
      Connectors[Target Connectors]
    end

    subgraph L1["Layer 1: Data"]
      DB[(SQL Server<br/>IM Database)]
    end

    L5 --> L1
    L4 --> L3
    L3 --> L1
    L2 --> L1
    JS --> Connectors
```

### Layer 1 — The Database

The **SQL Server database** *is* Identity Manager. Almost every behavior — security, processes, scripts, templates — is stored there. If you understand the schema, you understand the product.

- One database per instance. Production = SQL Server (Standard/Enterprise). Dev = SQL Express works.
- ~600+ tables. Don't panic — you only routinely touch ~50.
- Naming convention: `Person`, `ADSAccount`, `AADUser`, `SAPUser`, `QBMServer`, etc.
- A long-running background component, the **DBQueue Processor**, drains a work queue (`DialogDBQueue`) inside the DB. This is the heart of IM. Phase 4 covers it (`IM-DBQ`).

### Layer 2 — The Engine

#### Job Service

A Windows service (`OneIM Job Service`) that runs on one or more **Job Servers**. It picks up work assigned to it from the DB and executes it: provisioning a user in AD, sending an email, running a script, calling a connector.

- A small deployment has one job server. Big ones have many, sharded by function (sync server, provisioning server, mail server, etc.).
- Communicates with the DB via SQL and (optionally) HTTP.

#### DBQueue Processor

A separate process that reads queued tasks from the database (calculations, role re-evaluations, recalcs after a column change) and processes them. Tightly bound to the DB.

#### Connectors

The Job Service uses **connectors** to talk to target systems — modular DLLs that speak the target's protocol:

- AD / Azure AD via PowerShell + native APIs
- LDAP via LDAPS
- SAP via SAP .NET Connector
- Generic systems via SCIM, REST, CSV, or the **Unified Namespace (UNS)** generic schema

### Layer 3 — Application Services

#### API Server

A modern RESTful service (Kestrel-hosted). It speaks HTTP/JSON and is consumed by:

- The Web Portal (the Angular front-end is just an API client).
- Your custom Angular apps (Phase 6).
- Anything that hits its Swagger endpoint.

#### Web Application (legacy)

Older deployments use the IIS-hosted `Web Application` for the Web Portal. 9.x is fully on the Angular + API Server path.

### Layer 4 — Web Front-ends

- **Web Portal** — end-user portal: shop, approve, attest, profile.
- **Operations Support Portal** — for the team that runs IM.
- **Password Reset Portal** — self-service password reset.
- All of these are Angular apps backed by API Server endpoints.

### Layer 5 — Thick Clients

You install these on an admin workstation:

| Client | Used for |
| ------ | -------- |
| **Manager** | Day-to-day admin: identities, IT Shop, roles, attestation. |
| **Designer** | Schema, processes, scripts, security, customization. |
| **Synchronization Editor** | Designing connector projects. |
| **Object Browser** | Low-level look at any object in the DB. |
| **Launchpad** | Installer / launcher for everything else. |
| **Crypto Configuration** | Manage encryption keys. |
| **Database Compiler** | Recompile DB after schema/script changes. |

## Reference deployment topology

Production typically splits things across multiple servers:

```mermaid
flowchart TB
    subgraph DC["Data tier"]
      DB[(SQL Server<br/>IM DB)]
    end

    subgraph App["Application tier"]
      JS1[Job Server<br/>Sync]
      JS2[Job Server<br/>Provisioning]
      JS3[Job Server<br/>Update / Mail]
      APIS[API Server]
      WEB[IIS Web App]
    end

    subgraph Edge["Edge"]
      LB[Load Balancer / WAF]
    end

    Users((Internet users)) --> LB --> APIS
    LB --> WEB
    APIS --> DB
    WEB --> DB
    JS1 --> DB
    JS2 --> DB
    JS3 --> DB

    JS1 -.LDAPS.-> AD[(AD)]
    JS1 -.HTTPS.-> AAD[(Entra ID)]
    JS2 -.SAP RFC.-> SAP[(SAP)]
    JS3 -.SMTP.-> Mail[(Mail relay)]
```

You'll meet this diagram again in Phase 2 when you actually install everything.

## Data flow: a new hire end-to-end

```mermaid
sequenceDiagram
    participant HR as HR System
    participant IM as IM DB
    participant DBQ as DBQueue
    participant JS as Job Service
    participant AD as Active Directory
    participant Portal as Web Portal
    participant User as Bob (new hire)

    HR->>IM: Sync — new Person 'Bob'
    IM->>DBQ: enqueue: 'compute Bob's roles'
    DBQ->>IM: assign 'Marketing Analyst' role
    IM->>DBQ: enqueue: 'create AD account'
    DBQ->>JS: hand off provisioning job
    JS->>AD: create user, set groups
    AD-->>JS: success
    JS->>IM: write account back, mark success
    IM->>User: send welcome email + temp password
    User->>Portal: log in, request additional access
    Portal->>IM: shop request
    IM->>DBQ: route through approval workflow
```

## Exit criteria

- [ ] Name every box in Layer 1–5 and what it does.
- [ ] Sketch the production topology from memory.
- [ ] Trace a new-hire request through the system.

## Next

→ [Phase 2 — Installation](../phase-2-installation/)
