# Lab 04 — Connect Basic Target System (Active Directory)

> Phase 3 · Module `IM-CBS`. Combines "Connecting Basic Target Systems" + "New Hire Provisioning in AD" labs.

## Goal

1. Connect IM to your lab AD.
2. Sync existing users in.
3. Provision a new IM identity into AD as a fresh user.

## Prereqs

- Lab AD running (lab VM works fine — install AD DS as another role, single-domain).
- Service account in AD with: read all, create users in target OU, modify membership.

## Steps

### 1. Sync project

1. **Sync Editor → New** → Active Directory connector.
2. Domain: `corp.local` (or whatever).
3. Connection: LDAPS, port 636, service account creds.
4. Wizard generates default schema mappings.
5. Target OU for new users: `OU=Users,OU=Lab,DC=corp,DC=local`.

### 2. Initial sync (read-only)

- Workflow direction: **AD → IM**.
- Simulate. Expect: N AD users imported as `ADSAccount` rows.
- Run. Watch the sync log.
- Verify in Manager: **Active Directory → Domains → corp.local → User accounts** — all imported users visible.

### 3. Reconciliation with Persons

- Existing AD users probably have a matching `Person` (from Lab 03 or your dataset).
- IM auto-correlates if `ADSAccount.SAMAccountName == Person.CentralAccount` (default match rule).
- For unmatched accounts, manually link or expand the rule.

### 4. Account Definition

- **Manager → Active Directory → Account definitions → New**.
- Name: `AD: Default User`.
- Container: target OU.
- Template for SAMAccountName: `firstname.lastname` (lowercase).
- Default groups: `VPN-Users`, `All-Employees`.

### 5. Provision a new identity

- **Manager → Employees → New**: `Carol Diaz`, dept Marketing.
- Assign Account Definition `AD: Default User`.
- Save.

### 6. Watch the magic

- IM creates `ADSAccount` row for Carol immediately.
- DBQueue fires → Job Queue picks up provisioning job.
- AD Job Server connects to AD → creates `carol.diaz` in target OU.
- Default groups added.
- A few seconds later, AD Users & Computers shows Carol.

### 7. Verify end-to-end

- AD: user `carol.diaz` exists, in `VPN-Users` and `All-Employees`.
- IM: Carol's `ADSAccount` shows linked, `IsAccountDisabled = 0`.
- IM: Carol has the entitlements she should.

## Time

3–4 hours first time.

## What you've learned

- AD connector setup.
- Account Definition: the bridge from Identity to target account.
- Full new-hire provisioning in action.
- The `ADSAccount` ↔ `Person` correlation model.
