# TP02 — Triggers, automatic updates and auditing

## Goal

TP02 focuses on Oracle triggers that automate data transformations, propagate changes, enforce business rules and record events.

The report is organized into three parts:

1. Automatic data transformation and updating.
2. Propagating or preventing updates to data.
3. Recording and auditing transactions on a table.

The report references the tables `EMPLOYES`, project/task-related data, `TAB_LOG` and `AuditTable_Log`. The screenshot of the complete schema and most SQL statements is not text-readable, so the examples below explain the required patterns rather than claiming to reproduce every original trigger verbatim.

## Part 1 — Automatic data transformation and updating

### 1. Convert employee names to uppercase

Requirement: the employee name (`nom`) stored in `EMPLOYES` must be converted to uppercase automatically.

A `BEFORE INSERT OR UPDATE` row trigger is a common way to normalize the value before it is stored:

```sql
CREATE OR REPLACE TRIGGER trg_employes_upper_nom
BEFORE INSERT OR UPDATE OF nom ON EMPLOYES
FOR EACH ROW
BEGIN
    :NEW.nom := UPPER(:NEW.nom);
END;
/
```

Test:

```sql
INSERT INTO EMPLOYES (/* required columns */)
VALUES (/* test values including a lowercase name */);

SELECT nom
FROM EMPLOYES;
```

The trigger uses `:NEW` to modify the incoming row. Replace the omitted columns with the actual schema.

### 2. Manage the employee primary key automatically

Requirement: generate `refemp` automatically.

One possible Oracle implementation uses a sequence and a `BEFORE INSERT` trigger. Use this pattern only if the class schema does not already use an identity column or another key-generation method.

```sql
CREATE SEQUENCE seq_employes
START WITH 1
INCREMENT BY 1;

CREATE OR REPLACE TRIGGER trg_employes_refemp
BEFORE INSERT ON EMPLOYES
FOR EACH ROW
WHEN (NEW.refemp IS NULL)
BEGIN
    :NEW.refemp := seq_employes.NEXTVAL;
END;
/
```

If the sequence already exists, do not create a duplicate. The starting value must also be chosen to avoid collisions with existing employee IDs.

## Part 2 — Propagate or prevent updates to data

### 1. Update an employee's `SalTo` (insertion case only)

The report specifies that `SalTo` is updated in the insertion case only. The precise formula and source columns are not legible in the report, so preserve the business rule from the original assignment rather than guessing it.

Trigger design checklist:

- Fire on `INSERT`.
- Use `:NEW` values for the row being inserted.
- Calculate or assign `SalTo` using the assignment's stated rule.
- Do not fire on updates if the requirement is insertion-only.

### 2. Update `nb_heures_effectuees`

The report includes an automatic update to the `nb_heures_effectuees` field. The exact table relationship and calculation are not sufficiently visible to reconstruct safely.

When implementing it, identify:
- Which task/assignment event changes the hours.
- Which project row receives the accumulated hours.
- Whether the trigger should respond to insert, update, delete, or more than one event.
- How changes to an existing task should avoid double-counting.

### 3. Automatically update `NbProjet`

The report tests that an employee's `NbProjet` becomes `1` after the employee is assigned to a project.

The intended concept is to maintain a project count when an employee/project relationship is created or removed. Verify the exact relationship table and whether the assignment expects a count increment, decrement, or recalculation.

### 4. Prevent a project manager from working on their own project

Requirement: prohibit a project manager from performing tasks on their own project.

This is a validation rule. Before inserting the assignment, compare the employee assigned to the task with the manager of the associated project. Reject an invalid assignment with `RAISE_APPLICATION_ERROR`.

```sql
-- Trigger logic pattern only: adapt table and column names.
IF employee_id = project_manager_id THEN
    RAISE_APPLICATION_ERROR(
        -20001,
        'A project manager cannot perform tasks on their own project'
    );
END IF;
```

Use a trigger on the assignment/task table, or another mechanism required by the exercise. The exact table and column names must come from your schema.

## Part 3 — Record and audit transactions

### 1. `TAB_LOG`

The report creates and uses a table named `TAB_LOG` to record a condition involving project hours. During testing, the report notes that a logging trigger did not always insert a row when both triggers were defined as `AFTER EACH ROW` on the same table.

The explanation in the report is that Oracle does not guarantee the execution order of multiple same-timing triggers in the way the implementation expected. The check could run before the hours update had taken effect, so it saw the old value.

The report's fix was to remove `FOR EACH ROW` from the checking trigger so that it runs at statement level, after row-level processing.

Conceptual trigger timing:

- `BEFORE EACH ROW`
- `AFTER EACH ROW`
- `AFTER STATEMENT`

This is the key lesson from the report: choose trigger timing based on when the changed data is available. Do not depend on an unspecified order between separate triggers with the same timing point.

### 2. `AuditTable_Log`

The report also creates an `AuditTable_Log` table for auditing. An audit table commonly records details such as the operation, affected row, timestamp and user, but the exact columns in the report screenshot are not legible. Use the actual assignment definition for the required structure.

An audit trigger generally uses:
- `INSERTING`, `UPDATING` and `DELETING` to identify the operation.
- `:OLD` values for the row before an update/delete.
- `:NEW` values for the row after an insert/update.
- `SYSDATE` or `SYSTIMESTAMP` for the event time.
- `USER` for the database user.

## Testing notes from the report

The report documents these observations:

- Automatic employee ID generation and uppercase conversion worked.
- Employee 2's `NbProjet` became `1`.
- A salary calculation test showed `40 * 600 = 24000`.
- `nb_heures_effectuees` was tested with a value of `40`.
- A task by the project director/manager produced an error, as intended.
- A project-hours test reached `110`, exceeding `100` planned hours.
- The logging issue described above was fixed by changing the checking trigger from row-level to statement-level.

## Useful trigger inspection commands

```sql
-- List triggers and their status in the current schema.
SELECT trigger_name, table_name, triggering_event, trigger_type, status
FROM user_triggers
ORDER BY table_name, trigger_name;

-- Display a trigger's stored source.
SELECT line, text
FROM user_source
WHERE type = 'TRIGGER'
  AND name = UPPER('TRIGGER_NAME')
ORDER BY line;

-- Compile an invalid trigger after correcting its source.
ALTER TRIGGER trigger_name COMPILE;

-- Show compilation errors.
SHOW ERRORS TRIGGER trigger_name;
```

## Key takeaways

- Use `BEFORE` triggers when incoming row values must be changed or validated.
- Use `:NEW` and `:OLD` according to the DML operation.
- Be precise about row-level (`FOR EACH ROW`) versus statement-level triggers.
- Avoid relying on an assumed order between independent triggers.
- Test both valid and invalid operations, then query the affected tables and logs.
