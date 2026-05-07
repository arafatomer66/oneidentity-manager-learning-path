# Lab 02 — Add Permission and Application Role

> Phase 3 · Module `IM-SEC`.

## Goal

Create a custom application role `CCC_HR_Read_Only` that lets its members read `Person` data but not write it. Verify by logging in as a member.

## Steps

1. **Designer → Permissions Editor → New permission group**.
   - Name: `CCC_HR_Read_Only`.
   - Add permission: `Person` table → **read** allowed, write/insert/delete denied.
2. **Manager → Identity Management → Application Roles → New**.
   - Name: `CCC HR Read-Only`.
   - Bind to permission group `CCC_HR_Read_Only` (created above).
3. Pick a test identity (create one if needed). Add as a member of the new application role.
4. Log out. Log in as the test identity (or use **Run As** in Manager).
5. Open Identity Management → Employees → pick a person.
6. Verify: properties are visible, **Save** is greyed out / fails with permission denied.

## Variations

- Add column-level rules: read on `firstname`, `lastname` but masked on `salary`.
- Add an object permission so the user can only see Persons in their own department.

## Time

30–45 minutes.

## What you've learned

- The Application Role → Permission Group → Permissions chain.
- How to scope DB-level access without writing SQL.
- How to verify by impersonation.
