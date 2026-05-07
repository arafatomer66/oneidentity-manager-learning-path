# Architecture Diagrams

## Logical layers

```mermaid
flowchart TB
    subgraph L5["Layer 5 · Thick Clients"]
      Mgr[Manager]
      Dsg[Designer]
      SE[Sync Editor]
      OB[Object Browser]
      LP[Launchpad]
    end

    subgraph L4["Layer 4 · Web Front-Ends"]
      WP[Web Portal — Angular]
      OWP[Operations Support Portal]
      PWD[Password Reset Portal]
    end

    subgraph L3["Layer 3 · App Services"]
      API[API Server — Kestrel/REST]
      IIS[IIS Web Application — legacy]
    end

    subgraph L2["Layer 2 · Engine"]
      JS[Job Service]
      DBQP[DBQueue Processor]
      Conn[Target Connectors]
    end

    subgraph L1["Layer 1 · Data"]
      DB[(SQL Server — IM Database)]
    end

    L5 --> L1
    L4 --> L3
    L3 --> L1
    L2 --> L1
    JS --> Conn
```

## Lab deployment (single VM)

```mermaid
flowchart LR
    Box["One Windows VM<br/>SQL Server + Job Service +<br/>API Server + Web Portal +<br/>Manager / Designer / Sync Editor"] -.connector.-> AD[Local AD]
```

## Small production

```mermaid
flowchart TB
    subgraph DataTier
      SQL[(SQL Server)]
    end
    subgraph AppTier
      JS1[Job Server]
      WEB[API Server +<br/>Web Portal]
    end
    subgraph Mgmt
      Admin[Admin workstation<br/>thick clients]
    end
    subgraph Targets
      AD[(AD)]
      AAD[(Entra ID)]
    end

    Admin --> SQL
    JS1 --> SQL
    WEB --> SQL
    JS1 -.LDAPS.-> AD
    JS1 -.HTTPS.-> AAD
```

## Large production with HA

```mermaid
flowchart TB
    subgraph Edge
      LB[Load Balancer / WAF]
    end
    subgraph DataTier
      SQL[(SQL Server<br/>Always-On AG)]
    end
    subgraph AppTier
      JS_Sync[Job Server: Sync]
      JS_Prov[Job Server: Provisioning]
      JS_Mail[Job Server: Mail/Reports]
      API1[API Server #1]
      API2[API Server #2]
      WEB1[Web Portal #1]
      WEB2[Web Portal #2]
    end

    LB --> API1
    LB --> API2
    LB --> WEB1
    LB --> WEB2

    API1 --> SQL
    API2 --> SQL
    WEB1 --> SQL
    WEB2 --> SQL
    JS_Sync --> SQL
    JS_Prov --> SQL
    JS_Mail --> SQL

    JS_Sync -.LDAPS.-> AD[(AD)]
    JS_Sync -.HTTPS.-> AAD[(Entra ID)]
    JS_Prov -.SAP RFC.-> SAP[(SAP)]
    JS_Mail -.SMTP.-> Mail[(Mail relay)]
```

## Database modules

```mermaid
flowchart TB
    QBM[QBM<br/>base / framework]
    QBM --> DPR[DPR<br/>process metadata]
    QBM --> QER[QER<br/>identities, IT shop, attestation, compliance]

    QER --> ADS[ADS<br/>Active Directory]
    QER --> AAD[AAD<br/>Entra ID]
    QER --> SAP[SAP]
    QER --> LDP[LDP<br/>LDAP]
    QER --> CSM[CSM<br/>SCIM/cloud]

    QER --> CCC[CCC<br/>YOUR custom code]
```

## Auth & request flow

```mermaid
sequenceDiagram
    participant U as User
    participant Brow as Browser
    participant API as API Server
    participant DB as IM DB

    U->>Brow: open portal
    Brow->>API: /auth/authorize
    API-->>Brow: login page (or federated redirect)
    Brow->>API: creds → /auth/token
    API->>DB: validate Person + roles
    API-->>Brow: bearer token
    Brow->>API: GET /portal/persons   (Authorization: Bearer ...)
    API->>DB: SELECT (perm-filtered)
    DB-->>API: rows
    API-->>Brow: JSON
```
