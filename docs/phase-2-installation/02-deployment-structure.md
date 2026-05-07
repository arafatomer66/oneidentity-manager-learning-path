# 2.2 — Deployment Structure (`IM-BDS`)

> Course module **IM-BDS**.
> Topics: Framework and Front-Ends — Web Application • Framework and Front-Ends — Operational Front-Ends • Identity Manager Service (Jobserver).
> Demos: Web-application walkthrough • Connection string • Installation review admin workstation • Manager walkthrough • IM Job-service walkthrough.

## The "Framework"

IM calls the whole stack the **Framework**. It's the same database, same schema, same engine — but you get to it through different Front-Ends depending on what you're doing.

```mermaid
flowchart TB
    subgraph FE["Front-Ends"]
      WP[Web Portal<br/><i>Web Application</i>]
      MGR[Manager<br/><i>Operational</i>]
      DSG[Designer<br/><i>Operational</i>]
      SE[Sync Editor<br/><i>Operational</i>]
      OB[Object Browser<br/><i>Operational</i>]
    end

    subgraph CORE["Framework Core"]
      DB[(IM Database)]
      JS[Identity Manager Service<br/>= Jobserver]
    end

    FE --> DB
    JS --> DB
```

## Front-end #1 — Web Application (end users)

The thing your users see. Either:

- **Angular Web Portal + API Server** (modern, 9.x).
- **Classic ASPX Web Portal** (legacy, 8.x and below).

### Connection string

The Web Application stores its DB connection string in `appsettings.json` (modern) or `web.config` (classic). It's encrypted with the .key file deployed alongside.

> **Demo (`IM-BDS`):** open `appsettings.json` for the API Server, locate `ConnectionStrings`, then look at the same connection in Designer → Database → Connection.

## Front-end #2 — Operational Front-Ends (admins)

These are the thick clients. You'll spend hours in them. Quick map:

| Tool | What it's for | When you'll use it |
| ---- | ------------- | ------------------ |
| **Manager** | Day-to-day admin: identities, IT Shop, roles, attestation, reports | Daily |
| **Designer** | Schema, processes, scripts, security, web project, customization | Whenever you customize |
| **Synchronization Editor** | Build & maintain sync projects (one per target) | Setting up targets |
| **Object Browser** | Look at any DB object low-level, run ad-hoc queries | Debugging |
| **Launchpad** | Wizards: install, update, compile, configure | Install / patch days |
| **Crypto Configuration** | Manage the .key file & encrypted DB columns | Rare — install / key rotation |
| **Database Compiler** | Recompile the DB after script/schema changes | After every customization |

> **Demo (`IM-BDS`):** *Manager walkthrough* — open Manager → expand Identity Management → Employees. Note the navigation pane is generated from the schema; you can extend it.

## Identity Manager Service (Jobserver)

```mermaid
flowchart LR
    DB[(IM DB<br/>Job Queue table)] -->|polls every n sec| JS[Job Service]
    JS -->|spawns| PS[Process Step Handler]
    PS -->|uses| Conn[Target Connector<br/>e.g. ADS, AAD, SAP]
    Conn -->|protocol calls| Target[Target System]
    Conn -->|results| PS
    PS -->|writes back| DB
```

Mechanics:

- The service **polls** the DB for jobs assigned to it (`JobQueue` table).
- For each job it determines the **process step handler** (a class — `VI.HandlerLogic.Foo`).
- The handler executes — calls a connector, runs a script, sends mail, etc.
- Results & errors are written back to the queue row.

### Server functions

Each Jobserver advertises **server functions** it can perform: AD connector, AAD connector, SMTP, FTP, Synchronization, etc. Jobs are routed only to servers with the right function.

This is how you scale: add a Jobserver inside the AD network and give it the AD function; the central one handles the rest.

> **Demo (`IM-BDS`):** *IM Job-service walkthrough* — open services.msc, find OneIM Job Service, look at its log file (default `C:\ProgramData\One Identity\One Identity Manager\Service\JobService.log`).

## Reference deployments

### Lab (single VM)

```mermaid
flowchart LR
    All[One VM<br/>SQL + Job + Web + Clients] --> Targets[Lab AD]
```

### Small production

```mermaid
flowchart LR
    SQL[(SQL Server)]
    JS1[Job Server]
    WEB[API Server + Web Portal<br/>on one app server]
    Admin[Admin workstation<br/>thick clients]

    Admin --> SQL
    JS1 --> SQL
    WEB --> SQL
    JS1 -.connector.-> Targets
```

### Large production

```mermaid
flowchart TB
    subgraph DataTier
      SQL[(SQL Server<br/>Always-On AG)]
    end
    subgraph AppTier
      JS_Sync[Job Server: Sync]
      JS_Prov[Job Server: Provisioning]
      JS_Mail[Job Server: Mail/Reports]
      API1[API Server #1]
      API2[API Server #2]
      WEB[IIS Web Portal]
    end
    subgraph Edge
      LB[Load Balancer]
    end

    LB --> API1
    LB --> API2
    LB --> WEB
    API1 --> SQL
    API2 --> SQL
    WEB --> SQL
    JS_Sync --> SQL
    JS_Prov --> SQL
    JS_Mail --> SQL
    JS_Sync -.LDAPS.-> AD
    JS_Prov -.SAP RFC.-> SAP
    JS_Mail -.SMTP.-> Mail
```

## Hardware sizing rule of thumb

(Phase 4 deployment-planning module `IM-DPL` covers this in full; quick numbers here.)

| Identities | DB CPU/RAM | Jobservers | App tier |
| ---------- | ---------- | ---------- | -------- |
| < 10k | 4 vCPU / 16 GB | 1 | 1 box |
| 10k–50k | 8 vCPU / 32 GB | 2–3 | 2 boxes (HA) |
| 50k–250k | 16 vCPU / 64 GB | 4–6 | 4 boxes |
| > 250k | dedicated team — engage One Identity sizing services | | |

## Next

→ [2.3 — Configuration vs Customizing](03-configuration-vs-customizing.md)
