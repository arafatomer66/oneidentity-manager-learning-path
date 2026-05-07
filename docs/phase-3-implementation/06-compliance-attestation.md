# 3.6 — Compliance & Attestation (`IM-BCA`)

> Course module **IM-BCA**.
> Topics: Compliance • Attestation & Re-certification • Review.
> Labs: Preventive and Detective Compliance • Attestation and Recertification • Simple Active Directory Group Attestation.

## Two governance disciplines

```mermaid
flowchart LR
    subgraph Compliance["Compliance"]
      direction TB
      C1[Preventive<br/>'don't let it happen']
      C2[Detective<br/>'flag if it happened']
      C3[Mitigating Control<br/>'documented exception']
    end

    subgraph Attestation["Attestation"]
      direction TB
      A1[Periodic re-certification<br/>'still needed?']
      A2[Ad-hoc attestation<br/>'review now']
    end
```

## Compliance: SoD and rules

A **compliance rule** is a SQL-like condition that must NOT be true. The classic example: Segregation of Duties.

> Rule: *No identity should hold both `Cashier` and `Auditor`.*

### Preventive vs Detective

- **Preventive** — IM blocks the assignment as soon as it would violate. The user requesting `Auditor` while holding `Cashier` is told no.
- **Detective** — IM allows the assignment but flags it for review. Useful when the rule is too sensitive to block hard.

### Mitigating Controls

When a violation is unavoidable (e.g. the only auditor in a small team also has to be a cashier), you attach a **mitigating control** — a documented justification and compensating action — to the violation. Auditors see the rule fired *and* the documented mitigation.

### Lab: simple SoD rule

> **Lab (`IM-BCA`)**: Preventive and Detective Compliance.

1. Manager → Compliance & Risk Index → Compliance Rules → New.
2. Rule: *Person holds AD group `Cashier` AND AD group `Auditor`*.
3. Severity: High.
4. Mode: Preventive (test) → Detective (compare).
5. Assign two AD groups to a test identity.
6. Watch IM block (preventive) or flag the violation (detective) in the violation list.

## Attestation

A scheduled review of *who has what*. You don't trust the access list — you make somebody look at it and say "still good" or "remove it."

```mermaid
flowchart LR
    Schedule[Attestation Policy<br/>e.g. quarterly] --> Pop[Population<br/>'all AD admin group members']
    Pop --> Cases[One case per identity-entitlement pair]
    Cases --> Approver((Approver))
    Approver -->|approve| Keep[Access kept]
    Approver -->|reject| Revoke[Access revoked]
    Approver -->|delegate| Other((Other approver))
```

### Anatomy

- **Attestation Policy** — what to attest (the SQL-like condition selecting the population).
- **Schedule** — quarterly, monthly, ad-hoc.
- **Approver** — manager-of-account-owner / role-owner / data-owner / fixed user.
- **Cases** — one row per item to review.
- **Decision** — approve / reject / delegate.

### Common attestation campaigns

| Campaign | Population | Approver |
| -------- | ---------- | -------- |
| Manager review | All access of direct reports | Manager |
| AD admin re-cert | Members of AD admin groups | Group owner |
| App owner review | All access in app X | Application owner |
| Privileged access | Anyone with high-risk entitlement | CISO delegate |

### Lab: AD group attestation

> **Lab (`IM-BCA`)**: Simple Active Directory Group Attestation.

1. Manager → Attestation → Attestation Policies → New.
2. Policy: "Members of AD group `Domain Admins`".
3. Approver: AD group owner.
4. Schedule: Run once now.
5. Log in as the approver in Web Portal → review cases → approve some, reject one.
6. Verify the rejected member's group membership is queued for removal.

## Risk Index

Each entitlement, role, and identity carries a **risk index** (0–1). Computed from intrinsic risk + inherited risk. IM uses it to:

- Color-code entitlements in attestation (red = high risk).
- Drive risk-based approval (high-risk → extra approver).
- Prioritize attestation (review high-risk first).

You configure risk weights in Manager → Risk Index Functions.

## Reporting on compliance

Standard reports out of the box:

- Compliance violations (open / mitigated / cleared).
- Attestation completion by approver.
- Toxic combinations (top SoD violators).
- Privileged access census.

Subscriptions email these on a schedule (covered in `IM-BRP`).

## Tips

- Start **detective** for new rules. Convert to preventive only when violation count is near zero.
- Attestation fatigue is real — campaigns with 1,000 cases get rubber-stamped. Scope down.
- Make **non-compliance** visible by linking compliance reports to a manager dashboard.

## Next

→ [3.7 — Reporting](07-reporting.md)
