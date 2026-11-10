# SQL and Oracle command reference

A compact reference for the commands used throughout TP01, TP02 and TP03.

## Session and schema inspection

```sql
SHOW USER;
SHOW CON_NAME;

SELECT table_name FROM user_tables ORDER BY table_name;
SELECT view_name FROM user_views ORDER BY view_name;
SELECT sequence_name FROM user_sequences ORDER BY sequence_name;
SELECT trigger_name, status FROM user_triggers ORDER BY trigger_name;
SELECT db_link, username, host FROM user_db_links;
```

## Table inspection

```sql
DESC table_name;

SELECT column_name, data_type, nullable
FROM user_tab_columns
WHERE table_name = UPPER('TABLE_NAME')
ORDER BY column_id;
```

## Data manipulation

```sql
INSERT INTO table_name (column1, column2)
VALUES (value1, value2);

UPDATE table_name
SET column1 = value1
WHERE primary_key = value;

DELETE FROM table_name
WHERE primary_key = value;

COMMIT;
ROLLBACK;
```

Always inspect the target rows before running an `UPDATE` or `DELETE`.

## Trigger inspection and compilation

```sql
SELECT trigger_name, table_name, triggering_event, trigger_type, status
FROM user_triggers;

ALTER TRIGGER trigger_name COMPILE;
SHOW ERRORS TRIGGER trigger_name;
```

## View inspection

```sql
SELECT text
FROM user_views
WHERE view_name = UPPER('VIEW_NAME');
```

## Sequence inspection

```sql
SELECT sequence_name, last_number, increment_by
FROM user_sequences;
```

## Database links

```sql
SELECT db_link, username, host FROM user_db_links;

-- Example remote query; substitute a real object and link.
SELECT * FROM remote_table@database_link_name;
```

## SQL*Plus helpers

```sql
SET LINESIZE 180;
SET PAGESIZE 100;
SET SERVEROUTPUT ON;

-- Run a script file from SQL*Plus.
@path/to/script.sql
```

## Common Oracle trigger elements

| Element | Meaning |
|---|---|
| `:NEW.column` | New value for an inserted or updated row |
| `:OLD.column` | Previous value for an updated or deleted row |
| `BEFORE` | Trigger fires before the triggering operation |
| `AFTER` | Trigger fires after the triggering operation |
| `FOR EACH ROW` | Row-level trigger |
| `INSTEAD OF` | Trigger implements DML against a view |
| `INSERTING` | True while handling an insert |
| `UPDATING` | True while handling an update |
| `DELETING` | True while handling a delete |
| `RAISE_APPLICATION_ERROR` | Raise a custom Oracle application error |

## Safe testing habits

1. Test with a small, known dataset.
2. Use a `WHERE` clause for targeted updates and deletes.
3. Query the affected rows before and after DML.
4. Use `ROLLBACK` if the test is not meant to be saved.
5. Commit only after verifying the result.
6. Never store database passwords in Markdown or Git.
