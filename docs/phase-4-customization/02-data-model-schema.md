# 4.2 — Data Model & Schema Extensions (`IM-DSE`)

> Course module **IM-DSE — Data Model and Schema Extensions**.
> Topics: Identity Manager Schema Overview • Unified Namespace Concept • Database Schema Extension.
> Labs: Simple Schema Extension. Demos: Database Schema Walkthrough • UNS Walkthrough.

## The schema, mapped

IM's schema has roughly **600+ tables** organized into **modules**. Each module has a 3-letter prefix on its tables.

| Prefix | Module | What's in it |
| ------ | ------ | ------------ |
| **QBM** | Base / Framework | Servers, jobs, processes, scripts, dialog config |
| **QER** | Entitlements | Person, Org, IT Shop, Attestation, Compliance |
| **DPR** | DialogProcess | Process metadata |
| **ADS** | Active Directory | Users, groups, OUs, machines |
| **AAD / AOB** | Azure AD | Users, groups, roles |
| **EX0** | Exchange | Mailboxes |
| **LDP** | LDAP | Generic |
| **SAP** | SAP R/3 | Users, profiles, roles |
| **SHR** | SharePoint | |
| **CCC** | Customer custom | **Yours** |

You can browse them in **Designer → Schema → \[module\]**.

## The Person table — the heart

Most customizations touch `Person`. Selected columns:

| Column | Purpose |
| ------ | ------- |
| `UID_Person` | GUID primary key |
| `CentralAccount` | The IM-internal username |
| `LastName`, `FirstName` | Self-explanatory |
| `Department`, `JobDescription` | HR-derived |
| `UID_Manager` | Self-reference |
| `UID_Department`, `UID_Locality`, `UID_ProfitCenter` | FK to org tables |
| `IsInActive`, `IsTemporaryDeactivated` | Lifecycle flags |
| `EntryDate`, `ExitDate` | Hire/exit |
| `RiskIndex` | 0–1, computed |

## Unified Namespace (UNS)

When you have a target with no dedicated connector, IM gives you the **UNS** schema.

```mermaid
flowchart TB
    UNSRoot[UNSRoot<br/>'My Custom App'] --> UNSContainer[UNSContainer<br/>'OUs / partitions']
    UNSContainer --> UNSAccount[UNSAccount<br/>'logins']
    UNSContainer --> UNSGroup[UNSGroup<br/>'permissions']
    UNSAccount -->|UNSAccountInUNSGroup| UNSGroup
```

Two flavors per table:

- `UNSAccountB` — base / out-of-box columns.
- `UNSAccount` — a view layered on top with display logic.

You sync into `UNSAccountB` (and friends) from any custom source — CSV, REST, SCIM. The IT Shop, attestation, and compliance all work against UNS just like they would against AD.

## Schema Extensions — the right way

Goal: add a `CCC_DietaryPreference` column to `Person`.

### Step-by-step

1. **Designer → User Interface → Schema Editor**.
2. Open `Person` table.
3. Add new column:
   - **Internal name**: `CCC_DietaryPreference`
   - **Caption**: `Dietary Preference`
   - **Type**: text(64)
   - **Mandatory**: false
4. Save → triggers a **DB compile**.
5. Want a Manager UI for it? Designer → User Interface → Forms → \[Person main form\] → drag the new column onto a custom tab.
6. Want it on the Web Portal? Add it to the `imx-plugin-config.json` for your Person form via the API Server (Phase 6).
7. Want to expose it as a custom Person attribute reachable from scripts? It's already there: `$CCC_DietaryPreference$`.

> **Lab (`IM-DSE`)**: Simple Schema Extension. Add the column above and bind it to a Manager form.

### What never to do

- Don't add columns to QBM/QER/ADS/etc. tables via raw SQL `ALTER TABLE`. The Designer doesn't know about them; transports won't carry them; upgrades don't preserve them.
- Don't drop OOB columns. Even if your business doesn't use them, schema migrations assume their existence.

### Custom tables

If your concept doesn't fit on `Person` or other existing tables — say, a "BD Compliance Disclosure" object — make a new table:

1. Schema Editor → New table → name `CCC_BDCompliance`.
2. Add columns (PK is auto-created as `UID_CCCBDCompliance`).
3. If it should attach to a Person, add `UID_Person` FK.
4. Save → compile.
5. Generate forms via **Form generator** wizard.

## Reporting views

IM provides `vi_*` views that are security-aware (respect permission groups). When writing custom reports or BI integration, **always** read from `vi_*`, never raw tables.

Example: `vi_4_Person` instead of `Person`.

## Database walkthrough demo

> Demo: *Database Schema Walkthrough*. In Designer → Database → Schema Browser → expand `Person` → look at indexes, foreign keys, triggers. Notice how heavily indexed it is — IM ships with most queries pre-tuned.

## Next

→ [4.3 — Database Calculation & DBQueue](03-database-queue.md)
