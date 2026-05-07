# 3.4 — Roles (`IM-ROL`)

> Course module **IM-ROL**.
> Topics: Roles in Identity Manager Overview • Business and System Roles • Application Roles.
> Labs: Working with roles.

## Three flavors of role

```mermaid
flowchart TB
    Identity[Identity / Person]
    Identity --> BR[Business Role<br/><i>'Marketing Analyst'</i>]
    Identity --> SR[System Role<br/><i>Department / Cost Center / Location</i>]
    Identity --> AR[Application Role<br/><i>permissions inside IM tools</i>]

    BR -->|assigns| E1[Entitlements<br/>AD groups, SAP roles, …]
    SR -->|assigns| E2[Entitlements]
    AR -->|grants| Perms[Permissions inside Manager / Web Portal]
```

### Business Roles

Job functions: "Marketing Analyst", "Treasury Manager", "Tier 2 Help Desk." Manually modeled by your role engineering team. Built hierarchically.

A Business Role can be **manually assigned** to a Person, **dynamically assigned** based on conditions, or **requestable** through the IT Shop.

### System Roles

Auto-derived from **organizational data**: Department, Cost Center, Location, Business unit. Anybody in `IT/Infra/Network` automatically inherits the System Role for that department, which assigns the entitlements appropriate for it.

These are typically **dynamic** — change Bob's department in HR and his system roles change automatically tomorrow.

### Application Roles

Already covered in `IM-SEC`. They control what a person can do **inside Manager / Web Portal**, not what they have in target systems.

## Inheritance

Roles can be hierarchical and **inheritance** is configurable per-role:

- `IT/All Engineers` → `IT/Backend Engineers` → `IT/Backend Engineers/Senior`
- A senior engineer inherits everything from `All Engineers` plus `Backend Engineers` plus their own.

You configure the inheritance type when creating the role. Common choices:

| Inheritance | Behavior |
| ----------- | -------- |
| Direction `top-down` | Children inherit from parents |
| Direction `bottom-up` | Parents inherit from children (rare) |
| `No inheritance` | Each role is standalone |

## Assignment patterns

| Pattern | When to use |
| ------- | ----------- |
| **Direct assignment** (Person → Role) | One-off, exception |
| **Dynamic role membership** (rule-based) | Most common — "all Person.department = 'Finance'" |
| **Through IT Shop request** | User asks; manager approves |
| **Inherited via parent role** | Hierarchical |

## Working with roles — common screens

In **Manager**:

- *Identity Management → Employees → Bob → Roles tab* — what Bob currently holds.
- *Business Roles → \[role\] → Memberships tab* — who's in this role.
- *Business Roles → \[role\] → Entitlements tab* — what this role grants.
- *Identity Management → Departments / Cost Centers / Locations* — the system-role entry points.

> **Lab (`IM-ROL`)**: Working with roles. Create `CCC/Marketing Analyst`, assign three test identities, attach two AD groups as entitlements, verify they appear on the AD account, sync to AD, confirm the group membership lands.

## Recommended modeling discipline

- Keep **Business Roles** *job-shaped* (what does this person do?).
- Keep **System Roles** *org-shaped* (where do they sit in the company?).
- Use **dynamic** assignment wherever you can — it self-heals.
- If a role grants more than ~25 entitlements, split it.
- Name conventions matter. Many shops use `\<Function\>\<Sub\>\<Level\>` like `Finance/AP/Clerk`.

## Anti-patterns

- One mega-role "All Marketing" that hands out 200 entitlements — impossible to attest meaningfully.
- Manual assignments scattered across 5,000 identities — drift and audit nightmare.
- Mixing application roles into business roles — keep them separate concerns.

## Next

→ [3.5 — IT Shop & Approval](05-it-shop.md)
