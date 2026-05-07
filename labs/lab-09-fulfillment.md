# Lab 09 — Create a Fulfillment Process

> Phase 3 · Module `IM-BFP`.

## Goal

Build a custom process that fires when a Person's `CountryISO` is set to `BD` and sends a welcome email.

## Steps

### 1. Confirm SMTP

- Manager → Base Data → Mail definitions → check that an outbound SMTP server is configured.
- Make sure the Job Server with the **SMTP host** function is running.

### 2. New process

1. **Designer → Process Editor → New Process** under your CCC group.
2. Name: `CCC_PPerson_BD_Welcome`.
3. **Generating Condition**:
   - Event: `Update`.
   - Object class: `Person`.
   - Condition: `XObjectKey IN (SELECT XObjectKey FROM Person WHERE CountryISO = 'BD')`.
   - Trigger column: `CountryISO`.

### 3. Step 1 — Send mail

- Component class: `MailComponent`.
- Parameters:
  - `Server`: leave blank → uses default mail config.
  - `From`: `noreply@corp.local`.
  - `To`: `=$DefaultEmailAddress$` (binds to the Person's email).
  - `Subject`: `Welcome from the Bangladesh team`.
  - `Body`: `Hello $FirstName$, welcome aboard! ...`.
- Server function: any Job Server with SMTP enabled.

### 4. Save & enable

- Save the process.
- Mark it **enabled**.
- **Database Compile**.

### 5. Test

- In Manager, edit any test Person → set CountryISO to `BD` → save.
- Designer → Job Queue Info → wait for `CCC_PPerson_BD_Welcome` to appear.
- Watch it run → check mail (use a mailtrap-like sink for the lab).

### 6. Failure-handling experiment

- Break the SMTP config (wrong port). Set CountryISO to `BD` for another test Person.
- The job freezes with an SMTP error. Open the frozen job; read the exception.
- Fix SMTP. Right-click → Retry. Job re-runs and completes.

## Variations

- Add a Step 2: insert a row into a CCC audit table (`CCC_BDOnboardingLog`).
- Add a pre-script on Step 1: skip if `DefaultEmailAddress` is null.
- Schedule the same logic for `BD-X` (different prefix) — keep DRY by extracting a helper script.

## Time

2 hours.

## What you've learned

- Generating Conditions and how trigger column choice matters.
- Component classes and their parameters.
- Reading a frozen job and recovering from a transient error.
- Why server functions matter for routing.
