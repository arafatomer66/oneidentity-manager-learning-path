# Lab 03 — Import Authoritative Resources

> Phase 3 · Module `IM-BSC`.

## Goal

Stand up a sync project that reads identity data from a CSV (a stand-in for an HR system) and creates `Person` records.

## Steps

### 1. Prepare a CSV

Create `C:\IM\Lab\hr.csv`:

```csv
EmployeeID,FirstName,LastName,Department,Email,EntryDate
E001,Alice,Brown,Marketing,alice.brown@corp.local,2024-01-15
E002,Bob,Chen,Finance,bob.chen@corp.local,2024-02-01
E003,Asha,Khan,Engineering,asha.khan@corp.local,2024-03-01
```

### 2. New sync project

1. **Sync Editor → New project**.
2. Connector: **CSV connector**.
3. File: `C:\IM\Lab\hr.csv`.
4. Wizard auto-detects schema (six columns).
5. Target schema in IM: `Person`.

### 3. Mapping

| CSV column | IM column |
| ---------- | --------- |
| EmployeeID | PersonalNumber |
| FirstName | FirstName |
| LastName | LastName |
| Department | Department (free text — or map to `UID_Department` if already present) |
| Email | DefaultEmailAddress |
| EntryDate | EntryDate |

Match condition: CSV `EmployeeID` ↔ Person.PersonalNumber.

### 4. Workflow

- Direction: CSV → IM.
- "Insert missing" enabled.
- "Update existing" enabled.
- "Delete missing in IM": **disabled** (HR is *new*-only in this lab; deletion handled separately).

### 5. Simulate

- Run a simulation. Expect: 3 inserts, 0 updates, 0 deletes.

### 6. Run

- Save the project.
- Save & start.
- Watch the sync log: 3 Persons created.

### 7. Verify

- **Manager → Identity Management → Employees** — all three appear.
- Each has the right department, email, entry date.

## Variations

- Add a fourth row to the CSV. Re-run sync. Watch incremental insert.
- Change Bob's department in the CSV. Re-run. Watch update.
- Wire a **schedule** (every 15 minutes). Confirm it fires.

## Time

1–2 hours.

## What you've learned

- The Sync Editor → Connector → Mapping → Workflow flow.
- How "authoritative" sources differ from "connected" targets.
- The value of simulating before running.
