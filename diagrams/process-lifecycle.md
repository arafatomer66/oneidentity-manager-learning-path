# Process & Job Lifecycle

## A Job, from cradle to grave

```mermaid
stateDiagram-v2
    [*] --> Generated: trigger fires
    Generated --> Pending: enqueued
    Pending --> Running: server picks up
    Running --> Done: success
    Running --> Frozen: error
    Frozen --> Pending: manual retry
    Frozen --> Skipped: manual skip (audit!)
    Done --> [*]
    Skipped --> [*]
```

## Process composition

```mermaid
flowchart LR
    P[Process] --> S1[Step 1<br/>Component class +<br/>Pre-script]
    S1 -->|on success| S2[Step 2]
    S1 -->|on fail| Sf[Failure handler step]
    S2 -->|on success| S3[Step 3]
    S3 --> Done
    Sf --> Done
```

## DBQueue vs Job Queue

```mermaid
flowchart TB
    subgraph DBQ["DBQueue (in-DB)"]
      direction LR
      DT[Trigger] --> DQ[(DialogDBQueue)] --> DP[DBQueue Processor]
    end

    subgraph JQ["Job Queue (in-DB but executed off-server)"]
      direction LR
      JT[Process trigger] --> J[(JobQueue)] --> JSv[Job Service]
    end

    DP -.may enqueue.-> J
```

| | DBQueue | Job Queue |
| --- | ------ | --------- |
| Lives | In DB | In DB |
| Run by | DBQueue Processor (DB-bound) | Job Service (server-bound) |
| Purpose | Internal calculation | External / target-system work |
| Typical task | Recalc role membership | Push group membership to AD |
| Latency target | Seconds | Seconds–minutes |
| Failure mode | Auto-retry up to N | Frozen → manual retry |
