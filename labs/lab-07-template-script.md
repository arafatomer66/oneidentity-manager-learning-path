# Lab 07 — System Debugger & Person Export Script

> Phase 4 · Module `IM-BTS`. Combines two lab exercises from the official outline: *Using System Debugger* and *Person Export Script*.

## Goal

1. Write a custom VB.NET script that exports active Persons to CSV.
2. Use the System Debugger to step through it.

## Steps

### Part A — Author the script

1. **Designer → Script Library → New script**.
2. Group: CCC.
3. Name: `CCC_ExportActivePersons`.
4. Body:

```vb
Public Function CCC_ExportActivePersons(filepath As String) As Integer
    Dim count As Integer = 0
    Dim sw As New System.IO.StreamWriter(filepath, False, System.Text.Encoding.UTF8)

    sw.WriteLine("CentralAccount,LastName,FirstName,Department,EntryDate")

    Dim coll = Connection.CreateCollection("Person")
    coll.Where = "IsInActive = 0"
    coll.Load()

    For Each p In coll.Entities
        sw.WriteLine(String.Format("{0},{1},{2},{3},{4}",
            p.GetValue("CentralAccount").ToString(),
            p.GetValue("LastName").ToString(),
            p.GetValue("FirstName").ToString(),
            p.GetValue("Department").ToString(),
            p.GetValue("EntryDate").ToString()))
        count += 1
    Next

    sw.Close()
    Return count
End Function
```

5. Save.
6. **Database Compile** (Launchpad or Designer toolbar). Otherwise the new script isn't loaded.

### Part B — Run via System Debugger

1. **Designer → System Debugger → New session**.
2. In the immediate window:

```vb
? CCC_ExportActivePersons("C:\IM\Lab\persons.csv")
```

3. Press Enter. Result: integer (count of rows written).
4. Open `C:\IM\Lab\persons.csv` and verify the rows.

### Part C — Step through

1. Set a breakpoint on the `For Each` line in your script.
2. Run again from the debugger.
3. Step through one iteration. Inspect `p.GetValue("CentralAccount")` in the watch window.
4. Continue. Stop the debugger.

## Variations

- Add a parameter to filter by department.
- Add `Try / Catch` around the `For Each` body so one bad row doesn't abort the export.
- Schedule it via a process: every Monday morning, write to a network share.

## Time

1.5 hours.

## What you've learned

- Where scripts live (DB) and how they get into the running assembly (DB Compile).
- The `Connection.CreateCollection` pattern for reading entities.
- How to use the System Debugger to step through live code.
