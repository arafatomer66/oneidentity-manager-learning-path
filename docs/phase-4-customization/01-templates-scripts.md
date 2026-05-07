# 4.1 — Templates & Scripts (`IM-BTS`)

> Course module **IM-BTS — Basic Templates, Scripts**.
> Topics: Templates and Format Scripts • Scripts • VB.NET Basic Code Samples.
> Labs: Using System Debugger • Person Export Script.
> Demos: IM-BTS-01 Change Template Internalname • IM-BTS-02 Schema Editor for Templates • IM-BTS-03 Person Export Script.

## Templates

A **template** is a formula that auto-fills a column value based on other column values, on the same or related rows.

Example built-in template on `Person.CentralAccount`:

```vb
Value = $FirstName$ & "." & $LastName$
```

When `FirstName` or `LastName` changes, IM **recalculates** `CentralAccount` (driven by the DBQueue — Phase 4.3).

You edit templates in **Designer → Schema Editor → \[table\] → \[column\] → Template**.

### Common template patterns

| Goal | Formula |
| ---- | ------- |
| Concat | `$FirstName$ & " " & $LastName$` |
| Conditional | `If $IsExternal$ Then "X-" Else "" End If & $CentralAccount$` |
| Lookup | `GetValue("Department", "UID_Department", $UID_Department$, "Ident_Department")` |
| Count from related | `CCount("PersonHasObject", "UID_Person")` |

### Format scripts

A **format script** runs *before* save and validates / normalizes a value.

```vb
' Force CentralAccount to lowercase, strip diacritics
Value = VID_RemoveDiacritics(LCase(Value))

If Not VID_IsValid_AccountName(Value) Then
    Throw New Exception("CentralAccount contains invalid chars")
End If
```

## VB.NET scripts

Reusable code stored in the DB. Editable in **Designer → Script Library**.

### Calling pattern

A template, process step, or another script can call:

```vb
Result = VID_MyCustomScript(arg1, arg2)
```

Scripts are compiled into the IM assembly when you **Database Compile**.

### Person Export Script (lab)

> **Lab (`IM-BTS`)**: Person Export Script.
> Demo `IM-BTS-03` walks the same script.

Goal: export all active persons to a CSV.

```vb
Public Function CCC_ExportActivePersons(filepath As String) As Integer
    Dim count As Integer = 0
    Dim sw As New System.IO.StreamWriter(filepath)

    sw.WriteLine("CentralAccount,LastName,FirstName,Department")

    Dim coll = Connection.CreateCollection("Person")
    coll.Where = "IsInActive = 0"
    coll.Load()

    For Each p In coll.Entities
        sw.WriteLine(String.Format("{0},{1},{2},{3}",
            p.GetValue("CentralAccount").ToString(),
            p.GetValue("LastName").ToString(),
            p.GetValue("FirstName").ToString(),
            p.GetValue("Department").ToString()))
        count += 1
    Next

    sw.Close()
    Return count
End Function
```

Save → Database Compile → call from a process or System Debugger.

## System Debugger

> **Lab (`IM-BTS`)**: Using System Debugger.

The closest thing IM has to a REPL. You can:

- Set breakpoints in scripts.
- Step through templates as they evaluate.
- Watch variables.
- Run ad-hoc VB.NET against the live DB.

Open from Designer → Script Library → Debug. Start a session, fire a process, breakpoints catch.

## VB.NET basics for IM

You don't need deep VB.NET. You need:

- `If / End If`, `For Each`, `Select Case`.
- String concatenation with `&`.
- The IM helpers: `VID_*` and `Connection.*`.
- Try/Catch:

```vb
Try
    ' do thing
Catch ex As Exception
    VID_Write_Log("CCC", "MyScript", ex.Message)
    Throw
End Try
```

## Anti-patterns

- Putting business logic in templates that calls the network. Templates fire constantly — keep them pure.
- Scripts with side effects on unrelated tables. If you need that, write a *process*, not a script.
- Hard-coding UIDs. They differ per environment. Look them up by `Ident_*`.
- Editing OOB scripts (`VID_*`). Copy to a CCC script with a `CCC_` prefix.

## Demo: change a template's internal name

> Demo `IM-BTS-01`. Conceptual: when you rename a column the template references, you must also update the template formula. The Schema Editor has a refactor helper for this — use it; don't search-and-replace by hand.

## Next

→ [4.2 — Data Model & Schema Extensions](02-data-model-schema.md)
