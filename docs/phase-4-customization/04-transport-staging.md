# 4.4 — Transport & Staging (`IM-TRP`)

> Course module **IM-TRP**.
> Topics: Change Label and Change Label Management • Transport • Staging.
> Demo: Change label and Transport.

## The promotion problem

You build something in **Dev**. You need it in **Test**, then **Prod**. The thing is a bundle of:

- Schema changes (new column).
- New scripts.
- New processes.
- New roles, attestation policies, compliance rules, IT Shop products.
- Config-parameter values.

You can't just `git push`. The IM way is **Change Labels** + **Transport packages**.

```mermaid
flowchart LR
    Dev[(Dev DB)] -->|create change label| CL[Change Label<br/>'CCC: BD welcome v1.0']
    CL -->|export| TP[Transport Package<br/>.zip / .msb]
    TP -->|import into| Test[(Test DB)]
    TP -->|then import into| Prod[(Prod DB)]
```

## Change Labels

A Change Label is **a named bucket of database changes**. As you work, you tag every change you want to ship to the bucket.

In **Designer → Change Management → Change Labels**:

- New change label `CCC: BD Welcome v1.0`.
- Set as **active**.
- Now every change you save in Designer/Manager is auto-tagged with this label.
- (You can also retroactively assign existing changes to a label.)

You can have several labels active for parallel features. Switch between them in the toolbar.

## Building a transport package

When ready:

1. **Database Transporter** (Launchpad → Database Transporter).
2. Pick **Create transport file**.
3. Source: your active Change Label(s).
4. Output: `.zip` (or `.msb` for older versions).
5. Sign and timestamp it (recommended for prod chains).

The package includes:

- Schema deltas
- Object inserts/updates
- Script bodies
- Config parameters
- (Optionally) reference data

## Importing in the next environment

```mermaid
flowchart LR
    Pkg[Transport.zip] --> Importer[Database Transporter<br/>Import mode]
    Importer --> Sim[Simulate]
    Sim --> Decide{OK?}
    Decide -->|yes| Apply[Apply]
    Decide -->|no| Fix[Edit / regenerate]
    Apply --> Recompile[DB Compile]
    Recompile --> Smoke[Smoke test]
```

Always **simulate** before applying. The simulation log shows every object the package would touch and any conflicts.

After import: **Database Compile** is mandatory if scripts or schema changed. Otherwise the new code isn't loaded into the live assembly.

## Staging — environment hygiene

| Environment | Purpose | Source of data |
| ----------- | ------- | -------------- |
| **Dev** | Build features | Synthetic / sanitized HR |
| **Test / QA** | Validate transports, regression | Production-like (sanitized) |
| **Pre-prod** | Final rehearsal | Mirror of prod |
| **Prod** | Real users | Real |

Rules of thumb:

- **One-way flow** of code: Dev → Test → Prod. Never edit in Prod, ever.
- **Restore from prod** down to Dev periodically — keeps test data realistic.
- **Sanitize** PII when restoring down (Identity Manager has anonymization scripts).
- **Tag transports** with semver and link to a ticket / PR.

## What lives where

```mermaid
flowchart LR
    GitRepo[Git repo<br/>code-as-data export<br/>JSON / SQL] --> Build[CI build:<br/>generate transport]
    Build --> TP[Transport.zip]
    TP --> CD[CD pipeline]
    CD --> Test
    CD --> Prod
```

Mature shops treat IM customization like any other code: source-control the export, build the transport in CI, gate prod imports on PR approvals.

## Common pitfalls

| Symptom | Cause |
| ------- | ----- |
| Import "skipped" silently | Object already exists at higher version — fine. Or version comparison off — investigate. |
| New script doesn't run after import | Forgot Database Compile. |
| Schema change applies but Manager UI doesn't show it | Forms not in the same change label; export forms separately. |
| Roles imported, members empty | Person UIDs are env-specific; assignments don't transport directly. Use dynamic roles + sync. |

## Best practices

- **One feature, one change label.**
- **Lock the source environment** during build/export to avoid mid-flight changes.
- **Document each transport** with a release-notes file checked into Git.
- **Roll-back plan** — keep the previous transport so you can re-apply if a release goes bad. (Most IM changes aren't trivially reversible — plan for forward-fix.)

## Next

→ [4.5 — Deployment Planning](05-deployment-planning.md)
