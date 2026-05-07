# 3.3 — Framework Security (`IM-SEC`)

> Course module **IM-SEC**.
> Topics: The Identity Manager Security Model • Password Management • Database Access Scenarios • Data and Transaction Security • Authentication Modules and Logging.
> Labs: Add Permission and Application Role.

## The IM security model

IM enforces security at four layers:

```mermaid
flowchart TB
    L1[Layer 1: Authentication<br/>'who are you?']
    L2[Layer 2: Application Roles<br/>'what can you do?']
    L3[Layer 3: Permissions / DialogPermissions<br/>'on which tables/columns?']
    L4[Layer 4: Object Permissions<br/>'on which rows?']

    L1 --> L2 --> L3 --> L4
```

You configure these in **Designer → Permissions Editor** and **Manager → Identity Management → Application roles**.

## Authentication

IM supports many **authentication modules**:

| Module | Use |
| ------ | --- |
| `Person (table)` | Default — username/password against `Person` table |
| `User account` | Local DB user |
| `OAuth / OpenID` | SSO via federation provider |
| `RSA SecurID` | MFA |
| `Active Directory user account` | AD-backed |
| `Component authenticator` | Service-to-service |

You pick the module(s) at login. The `viadmin` system user uses **System User** module.

## Application Roles

The "what can you do" layer.

```mermaid
flowchart LR
    AR_Admin[Application Role:<br/>'Identity Management │ Identity Administrators']
    AR_HR[Application Role:<br/>'Identity Management │ Identity HR']
    AR_Audit[Application Role:<br/>'Auditors']

    P_Admin[Permission Group:<br/>vi_4_All_QER]
    P_HR[Permission Group:<br/>vi_4_HR]
    P_Audit[Permission Group:<br/>vi_4_Auditor]

    AR_Admin --> P_Admin
    AR_HR --> P_HR
    AR_Audit --> P_Audit

    Bob((Bob)) -.member of.-> AR_HR
    Carol((Carol)) -.member of.-> AR_Audit
```

- An **Application Role** groups users (e.g. "HR Admin").
- It is bound to one or more **Permission Groups** (`vi_4_*`) which list the actual DB-level permissions.
- Users get permissions transitively.

Out-of-box you have ~50 application roles (Identity Administrators, Auditors, Compliance Managers, IT Shop Administrators, …). You add custom ones for your processes.

> **Lab (`IM-SEC`):** Add Permission and Application Role.
> Create `CCC_HR_Read_Only`, bind it to a permission group with read-only on `Person`, assign Bob to it, log in as Bob, verify scope.

## Permissions / DialogPermissions

The fine-grained layer:

- **Permission group** = a named collection of table & column permissions.
- For each table: insert / update / delete / view, plus column-level masks.
- For each column: read / write, masked / unmasked.

Example: `vi_4_HR` has `update` on `Person.firstname`, `Person.lastname` but only `read` on `Person.salary`.

## Object permissions

Row-level. The most common pattern: managers see only their own subordinates.

Implemented via **WHERE clauses** on permission groups, evaluated against the logged-in user's identity. They feel like SQL row-level security — because effectively they are.

## Password management

Three angles:

1. **System users** (admin logins) have passwords in `DialogUser` — hashed with PBKDF2.
2. **Person passwords** (the IM identity itself) — stored encrypted, used for portal login if not federated.
3. **Target system account passwords** — IM can generate, store (encrypted), and provision passwords to targets. End users use the **Password Reset Portal** to change them.

Password **policies** are configured in Manager → Password policies. Length, complexity, history, character classes — all there.

## Database access scenarios

The course names these because they affect security thinking:

| Scenario | Connection user | Access pattern |
| -------- | --------------- | -------------- |
| **Front-end client** | logged-in IM user | Constrained by their app role + permissions |
| **Job Service** | dedicated service login | Broad — runs as system |
| **API Server** | dedicated service login | Brokers user calls; impersonates via session token |
| **Report Service** | service login | Read-only on selected views |
| **Admin DBA tool** | DBA's own login | Bypasses IM security — danger zone |

## Data and transaction security

- All client-DB traffic is encrypted (force `Encrypt=True` on the connection string).
- Sensitive columns (passwords, secrets) are **column-encrypted** with the .key file.
- All writes go through **DialogObject** transactions that respect templates, format scripts, and audit trails — bypassing them via raw SQL is the #1 way to corrupt an IM instance.

## Logging

- **Job Service log** — `JobService.log` (per server).
- **Web Application log** — application-level events.
- **API Server log** — request/response (configurable verbosity).
- **DialogJournal** table — audit trail of every CRUD on every IM object.
- **DialogJob** + **JobQueue** — process step results.

You'll learn to read these in Phase 5 (Troubleshooting).

## Best-practice quick list

- Never share `viadmin`. Create a personal admin app role.
- Use **service accounts** for connections, never personal accounts.
- Apply **least privilege** at the application-role level — start narrow, widen on demand.
- Rotate the .key file with **Crypto Configuration** if leaked. (Not trivial — plan it.)

## Next

→ [3.4 — Roles](04-roles.md)
