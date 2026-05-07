# Lab 06 — Preventive & Detective Compliance

> Phase 3 · Module `IM-BCA`.

## Goal

1. Build an SoD (Segregation of Duties) compliance rule.
2. Test in **detective** mode — observe violation.
3. Switch to **preventive** mode — observe block.
4. Add a **mitigating control** for an exception case.

## Steps

### 1. Pick the SoD pair

For the lab, use two AD groups: `Cashier` and `Auditor` (create them in AD if not present).

### 2. Build the rule

1. **Manager → Compliance & Risk Index → Compliance Rules → New**.
2. Name: `CCC SoD: Cashier × Auditor`.
3. Severity: High. Risk Index: 0.9.
4. Rule expression (UI builder): "Person holds AD group Cashier AND Person holds AD group Auditor."
5. **Mode: Detective** for now.
6. Save.

### 3. Trigger a violation

- Pick a test Person (Bob from Lab 03 works).
- Assign him both `Cashier` and `Auditor` AD groups (via direct assignment in Manager).
- Wait for DBQueue to recompute compliance (or run "Recompile compliance" manually).

### 4. Inspect the violation

- **Manager → Compliance & Risk Index → Compliance violations → Open** — Bob's violation appears.
- Click in: see the rule, the offending objects.

### 5. Switch to preventive

1. Open the rule → set **Preventive** mode.
2. Save.
3. Try to assign the same combination to another Person via the IT Shop → request blocked at validation. The user sees a clear error.

### 6. Mitigating control

For Bob (already violating):

1. **Manager → Compliance & Risk Index → Mitigating Controls → New**.
2. Name: `Approved exception: small team — Bob Smith`.
3. Description: "Manager-approved with quarterly review by CISO."
4. Attach to Bob's open violation.
5. Violation now shows "mitigated" — still flagged, but with documented justification.

## Time

1.5–2 hours.

## What you've learned

- Detective vs preventive enforcement modes.
- Where compliance recalc fits in the DBQueue.
- Mitigation as a first-class concept (not a deletion).
- How the rule hooks the IT Shop request flow.
