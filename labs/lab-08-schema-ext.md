# Lab 08 — Simple Schema Extension

> Phase 4 · Module `IM-DSE`.

## Goal

Add `CCC_DietaryPreference` to the `Person` table, surface it on the Manager form, and verify it through the API.

## Steps

### 1. Add the column

1. **Designer → User Interface → Schema Editor**.
2. Open `Person` table → **New column**.
3. Properties:
   - Internal name: `CCC_DietaryPreference`
   - Caption: `Dietary preference`
   - Type: `Text(64)`
   - Mandatory: false
4. Save.
5. **Database Compile** (Launchpad → Compile database). Wait for completion.

### 2. Surface it in Manager

1. Designer → User Interface → Forms → find the main Person form.
2. Drag a text-box control onto an unused tab (or create a new "CCC" tab).
3. Bind the control's data column to `CCC_DietaryPreference`.
4. Save the form.

### 3. Test in Manager

- Open Manager → Identity Management → Employees → pick a person.
- Navigate to your CCC tab.
- Enter "vegetarian" → Save.
- Reload the Person; value persists.

### 4. Test via API (optional — if Phase 6 set up)

- Open Swagger on the API Server.
- `GET /portal/persons/{uid}` — verify `CCC_DietaryPreference` is in the JSON response.
- `PATCH /portal/persons/{uid}` with `{"CCC_DietaryPreference": "vegan"}` — verify update.

### 5. Bundle into a Change Label

1. Designer → Change Management → Change Labels → New: `CCC_DietPref_v1`.
2. Set active.
3. (If you didn't do this before the schema change, add the change retroactively to the label.)
4. Optional: export a transport package for promoting to your Test environment (`IM-TRP` lab).

## Time

1.5 hours.

## What you've learned

- The end-to-end pattern: schema → compile → form → API.
- The `CCC_` naming convention and why it matters.
- Why DB Compile is mandatory after schema change.
- How customizations enter the transport pipeline via Change Labels.
