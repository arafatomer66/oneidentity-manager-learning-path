# 3.8 — Fulfillment Processes (`IM-BFP`)

> Course module **IM-BFP — Walkthrough Fulfillment Processes**.
> Topics: Fulfillment processes • Process monitoring.
> Labs: Create a Fulfillment process. Demos: Fulfillment process walkthrough • Jobqueue Info walkthrough.

## What's a process?

A **process** is a workflow in IM that executes when something happens. Examples:

- A new `ADSAccount` row → run `ADS_Provision_User`.
- A `Person.IsTemporaryDeactivated` flips to true → run `QER_PPersonAuto_Deactivate`.
- An attestation case is rejected → run `QER_PAttestationCase_RejectFollowUp`.

You see and edit them in **Designer → Process Editor**.

```mermaid
flowchart LR
    Trigger[Generating Condition<br/>'INSERT into ADSAccount where ...'] --> Proc[Process<br/>'ADS_PADSAccount_Insert']
    Proc --> S1[Step 1: Validate]
    S1 --> S2[Step 2: Connect]
    S2 --> S3[Step 3: Provision in AD]
    S3 --> S4[Step 4: Notify]
    S4 --> Done[Mark complete]
```

## Process step components

Each step has:

| Field | Meaning |
| ----- | ------- |
| **Component class** | The .NET handler (e.g. `VI.HandlerLogic.AdsHandler`) |
| **Pre/Post-script** | VB.NET scripts that run before/after |
| **Parameters** | Inputs (target object, value to set, etc.) |
| **Server function** | Which Job Server can run it |
| **Generating condition** | When this *step* fires within the process |

Steps connect via **success / fail** transitions — like a flowchart.

## Generating Conditions

The trigger that creates a process **instance** when a DB event occurs. SQL-shaped:

- `Insert: ADSAccount` → fire on every new AD account.
- `Update: Person.IsInActive` → fire when this column changes.
- `OnDemand` → fire only when invoked manually or from another process.

## Lab — Create a custom Fulfillment process

> **Lab (`IM-BFP`)**: Create a Fulfillment process.

Goal: when a Person's `CountryISO` is set to `BD` (Bangladesh), send a custom welcome email.

1. **Designer → Process Editor → New Process** under your CCC group.
2. Name: `CCC_PPerson_BD_Welcome`.
3. **Generating condition**: Update on `Person.CountryISO`, where new value = `'BD'`.
4. Add step **Send mail** (component class `MailComponent`).
5. Parameters: from = `noreply@yourco`, to = `Person.CentralAccount + '@yourco'`, subject + body.
6. Save → **Database Compile** → enable the process.
7. Test: change a test Person's country to BD in Manager. Watch the **Job Queue Info** for the process instance to appear and run.

## Process Monitoring — Job Queue Info

> Demo: *Jobqueue Info walkthrough*.

Open in Designer or Manager → **Job Queue Info**. You see:

- **Frozen jobs** — tried, failed, paused.
- **Pending jobs** — queued, waiting for a server.
- **Running jobs** — in flight.
- **Recent history** — last N completions / failures.

Right-click a frozen job → see exception, parameters, retry, or skip.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Running: server picks up
    Running --> Done
    Running --> Frozen: error
    Frozen --> Running: manual retry
    Frozen --> Skipped: manual skip
    Done --> [*]
```

## Best-practice process design

- **One concern per step.** Don't combine "validate input" and "send mail" in one step — split.
- **Idempotency** — design steps so a retry doesn't double-act.
- **Use server functions to route** to the right server (no provisioning to AD from the mail server).
- **Pre-scripts for guards.** If a condition isn't met, skip the step rather than fail it.
- **Audit the process** with `DialogJournal` writes for non-obvious decisions.

## Out-of-box vs CCC processes

- Out-of-box processes (`ADS_*`, `QER_*`) live in product modules — *don't* edit them. If you must, copy to CCC and disable the original.
- Custom processes go in **CCC group** with a `CCC_` prefix.

## Common pitfalls

| Symptom | Likely cause |
| ------- | ------------ |
| Process never fires | Generating condition wrong, or process disabled. |
| Process fires twice | Two GenCond rows match the same event — deduplicate. |
| Step frozen with `Object reference not set` | Parameter expression evaluated against null — guard it. |
| Process succeeds in dev, fails in prod | Server function not assigned to the prod server. |

## Next

→ [Phase 4 — Customization](../phase-4-customization/)
