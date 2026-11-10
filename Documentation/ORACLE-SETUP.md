# Oracle setup

This guide collects the environment steps needed before running the practical work.

## 1. Tools

The TP01 report uses **SQL Developer** as the Oracle database UI. The TP03 report specifies **Oracle Database 21c**, a multitenant setup, and two SQL*Plus sessions connected to the pluggable database `ORCLPDB`.

You can use either:

- **SQL Developer:** create a connection and run SQL in a worksheet.
- **SQL*Plus:** connect from a terminal and run SQL commands.

## 2. Create a SQL Developer connection

In SQL Developer:

1. Open **New Database Connection**.
2. Enter a connection name, username and password.
3. Set the hostname and listener port for your Oracle installation.
4. Select the correct connection type and service name.
5. Test the connection, then save it.

The TP01 report shows a local connection using the `ORCL` service. The TP03 report uses the pluggable database service `ORCLPDB`. Use the service name configured on your own machine.

## 3. Connect with SQL*Plus

**Template — replace the values:**

```bash
sqlplus username/password@//hostname:1521/service_name
```

For TP03, the two site sessions should be opened separately. The report describes two SQL*Plus sessions, one for `S1` and one for `S2`, using distinct database users.

```sql
-- Run in each SQL*Plus session to identify the current user/container.
SHOW USER;
SHOW CON_NAME;
```

## 4. Switch to the pluggable database

The TP03 report says to switch from the root container to `ORCLPDB` before creating the site users and objects.

```sql
-- Run as an account with the necessary administrative privileges.
ALTER SESSION SET CONTAINER = ORCLPDB;

SHOW CON_NAME;
```

If the PDB is not open, an administrator may need to open it from the root container:

```sql
-- Run with suitable administrative privileges from CDB$ROOT.
ALTER PLUGGABLE DATABASE ORCLPDB OPEN;
```

Do not repeatedly run the `OPEN` command if the PDB is already open.

## 5. Useful inspection commands

```sql
-- Current session
SHOW USER;
SHOW CON_NAME;

-- Tables owned by the current schema
SELECT table_name
FROM user_tables
ORDER BY table_name;

-- Views and triggers owned by the current schema
SELECT view_name FROM user_views ORDER BY view_name;
SELECT trigger_name, status FROM user_triggers ORDER BY trigger_name;

-- Database links visible to the current user
SELECT db_link, username, host FROM user_db_links;
```

## 6. Privileges

Creating users, database links, views, synonyms and triggers requires appropriate privileges. Use an administrator account only for administrative setup, then connect as the relevant TP schema user to create that site's objects.

> Do not paste credentials into a public repository, screenshots, or commit history.
