# 2.3 — Configuration vs Customizing (`IM-BCO`)

> Course module **IM-BCO**.
> The single most important conceptual distinction in IM. Internalize it now.

## The split

```mermaid
flowchart LR
    subgraph CFG["Configuration<br/>(supported, upgrade-safe)"]
      direction TB
      C1[Manager / Designer<br/>tick boxes & dropdowns]
      C2[Add a target system]
      C3[Define an IT Shop]
      C4[Edit an out-of-box process]
      C5[Designer 'overwrite'<br/>= rare exception]
    end

    subgraph CUS["Customizing<br/>(your code, your responsibility)"]
      direction TB
      U1[CCC module<br/>schema extensions]
      U2[Custom scripts in CCC]
      U3[Custom processes in CCC]
      U4[Custom Web Portal app]
      U5[Custom API endpoints]
    end

    Upgrade[Vendor upgrade<br/>QBM/QER/ADS/...] -.preserves.-> CFG
    Upgrade -.preserves.-> CUS
```

Both survive upgrades. The difference is **who owns the change**.

## Configuration

Anything you do via **Manager / Designer / Sync Editor** that the product was *designed* to let you do.

Examples:
- Building an attestation policy.
- Connecting an AD domain.
- Setting up an approval workflow.
- Authoring a report definition.
- Editing an out-of-box process to add a step.

These changes live in tables the vendor knows about. When IM 9.2 ships, those tables get migrated cleanly.

## Customizing

Anything where **you write code or extend the schema**. By convention all of this lives inside the **CCC module** (Customer-specific Custom Code).

| Customization | Goes into |
| ------------- | --------- |
| New columns on `Person` (e.g. `Person.UID_CCCDietPreference`) | CCC schema extension |
| New table for a custom concept | CCC schema |
| A reusable VB.NET script | CCC scripts |
| A custom process for a non-standard target | CCC processes |
| A custom Angular module in the Web Portal | Your `imx-plugin-config.json` registered package |
| A custom REST endpoint | API Server plug-in DLL |

Why: when the vendor ships a new version, **CCC is yours** — they don't touch it. So your customizations come along automatically.

## The "30-second rule"

If you can do it from a Manager menu in 30 seconds, it's configuration.
If you have to open Designer's script editor or write VB.NET, it's customizing.

## Anti-patterns to avoid

| Anti-pattern | Why it hurts |
| ------------ | ------------ |
| Editing an out-of-box script in QBM/QER directly | Next upgrade overwrites your change. |
| Adding columns to `Person` without going through the Schema Editor | Designer compile fails; not portable in transports. |
| Putting custom logic in a *system* role | Same: vendor ships a new system role and clobbers it. |
| Hardcoding object UIDs in scripts | UIDs differ per environment — never deploys. |
| Doing customization through SQL `INSERT` directly | Bypasses templates, format scripts, security — silently corrupts data. |

## The Schema Editor + CCC pattern

When you need a new column:

1. **Designer → User Interface → Schema Editor**.
2. Pick the table (or create a CCC table).
3. Add the column with proper `internalname` (`CCC` prefix by convention).
4. Save → Database Compile → Test.
5. Optional: bind it to a Manager form or a Web Portal field.
6. Bundle it into a **Change Label** for transport (covered in `IM-TRP`).

That column is now yours, future-proof, and transportable.

## Demo recap

> *(`IM-BCO` Demo: Configuration walkthrough.)*
> Open Designer → expand "Configuration parameters." Note how thousands of switches drive product behavior — toggling `QER\Person\Calculate` vs editing a script is the difference between configuration and customizing.

## Exit criteria

- [ ] You can give five examples of configuration and five of customizing.
- [ ] You know what CCC is and why customizations live there.
- [ ] You can explain why direct SQL on IM tables is dangerous.

## Next

→ [Phase 3 — Implementation](../phase-3-implementation/)
