# TP03 — Distributed database across two Oracle sites

## Goal

TP03 designs a simple distributed database on two Oracle sites, `S1` and `S2`, using a suppliers–products–projects scenario.

The report specifies Oracle Database 21c with a multitenant architecture and the pluggable database `ORCLPDB`. Two SQL*Plus sessions are opened, one for each site, using distinct users (`s1` and `s2`).

The practical work demonstrates:

- Horizontal and vertical fragmentation.
- Database links.
- Synonyms for transparent access.
- Global views that reconstruct the original relations.
- `INSTEAD OF` triggers that propagate DML to fragments.
- Queries and modifications across the distributed structure.

## 1. Environment and site sessions

Open two terminals or PowerShell windows and connect each to its corresponding site schema. The report uses `S1` and `S2` as the two logical sites.

```sql
-- Run with appropriate administrative privileges.
ALTER SESSION SET CONTAINER = ORCLPDB;

-- Check the active container and account.
SHOW CON_NAME;
SHOW USER;
```

Create or configure the two site users according to your Oracle installation and class instructions. The report indicates that each site user needs privileges to create and manage its database objects.

**Connection template:**

```bash
sqlplus s1/<password>@//<host>:1521/ORCLPDB
sqlplus s2/<password>@//<host>:1521/ORCLPDB
```

Use your actual host, service name and credentials. Never commit passwords.

## 2. Create the fragments

The report distributes the relations as follows:

| Relation / fragment | Site | Distribution described |
|---|---|---|
| `Projet` | S1 | Entire project table exists on S1 |
| `Produit1` | S1 | Product details: `nump`, `nomp`, `couleur`, `poids`, `prix` |
| `Produit2` | S2 | Vertical fragment: `nump` and `ville` |
| `Fournisseur1` | S1 | Suppliers from the West region |
| `Fournisseur2` | S2 | Suppliers from the Centre region |
| `Commande1` | S1 | Orders from West-region suppliers |
| `Commande2` | S2 | Orders from Centre-region suppliers |

The report describes `Produit1` and `Produit2` as vertical fragments because the product attributes are split across sites. The supplier and order fragments are described by region, which is horizontal fragmentation.

### Fragmentation concepts

- **Horizontal fragmentation:** different rows of a relation are stored at different sites.
- **Vertical fragmentation:** different columns of a relation are stored at different sites. A key such as `nump` is retained to reconnect the fragments.
- **Reconstruction:** combine the fragments to present the original logical relation.

The exact `CREATE TABLE` statements and all column data types should be taken from the SQL shown in your original practical work or your own script. The report text confirms the fragment names and attributes above, but not every definition is machine-readable.

## 3. Insert test data

The report inserts initial data directly into the local fragments, before using triggers. This allows each site and fragment to be tested independently.

Check each local table:

```sql
SELECT * FROM Projet;
SELECT * FROM Produit1;
SELECT * FROM Fournisseur1;
SELECT * FROM Commande1;
```

Run the equivalent checks for the S2 fragments in the S2 session.

## 4. Create database links

A database link allows one Oracle schema to access objects in another database/schema.

**Template — run in the schema that needs remote access:**

```sql
CREATE DATABASE LINK link_to_s2
CONNECT TO s2 IDENTIFIED BY "<password>"
USING 'ORCLPDB';
```

The `USING` value must resolve to a valid Oracle Net service name in your environment. A database link stores connection information, so protect credentials and avoid putting real passwords in a public repository.

Inspect links:

```sql
SELECT db_link, username, host
FROM user_db_links;
```

Test a remote query using the actual remote object name:

```sql
SELECT * FROM <remote_table>@link_to_s2;
```

## 5. Create synonyms for transparency

A synonym provides a local name for a remote object. It allows queries to use a simpler name instead of repeating the database-link syntax.

```sql
-- Template: adapt remote object and link names.
CREATE SYNONYM remote_fournisseur
FOR fournisseur2@link_to_s2;
```

Then:

```sql
SELECT * FROM remote_fournisseur;
```

A synonym does not copy the remote data; it is a naming layer.

## 6. Create global views

The report creates global views on both S1 and S2. These views reconstruct the logical relations from their fragments and give applications a unified interface.

Conceptual examples:

```sql
-- Horizontal reconstruction pattern:
CREATE OR REPLACE VIEW Fournisseur AS
SELECT * FROM Fournisseur1
UNION ALL
SELECT * FROM remote_fournisseur;

-- Vertical reconstruction pattern:
-- Join the two product fragments using their common key.
CREATE OR REPLACE VIEW Produit AS
SELECT p.nump, p.nomp, p.couleur, p.poids, p.prix, v.ville
FROM Produit1 p
JOIN remote_produit2 v
  ON v.nump = p.nump;
```

These are **illustrative patterns**, not guaranteed copy/paste definitions. Confirm the exact column list, constraints, fragment predicates and remote synonyms in your implementation. `UNION ALL` is appropriate only when the horizontal fragments are disjoint or duplicate rows are intentionally retained.

## 7. Implement `INSTEAD OF` triggers

A normal view may not support the distributed insert/update/delete operations required by this practical work. The report implements `INSTEAD OF` triggers on global views to forward operations to the correct underlying fragments.

The TP03 report demonstrates:

- Insert into the global `Fournisseur` view: route a new supplier to the correct regional fragment.
- Insert into the global `Produit` view: distribute the product attributes between the vertical fragments.
- Update product prices: apply a 2% increase through an `INSTEAD OF` trigger on the `Produit` view.
- Delete orders where quantity is greater than 1000 through the `Commande` view.

### Example: 2% price increase

```sql
UPDATE Produit
SET prix = prix * 1.02;
```

The view's `INSTEAD OF UPDATE` trigger must propagate the changed values to the fragment that stores `prix`. The report tests the values before and after the operation.

### Example: delete large orders

```sql
DELETE FROM Commande
WHERE qte > 1000;
```

The `INSTEAD OF DELETE` trigger must identify the correct fragment and delete the corresponding local row.

### Trigger structure template

```sql
CREATE OR REPLACE TRIGGER trg_global_view_dml
INSTEAD OF INSERT OR UPDATE OR DELETE ON global_view
FOR EACH ROW
BEGIN
    IF INSERTING THEN
        -- Route the new row to the correct fragment(s).
        NULL;
    ELSIF UPDATING THEN
        -- Propagate changed values to the fragment(s).
        NULL;
    ELSIF DELETING THEN
        -- Delete the matching row from the fragment(s).
        NULL;
    END IF;
END;
/
```

Replace the `NULL` placeholders with the actual routing logic. The correct fragment depends on the fragmentation rule and the key values.

## 8. Queries demonstrated

The report lists these distributed-query exercises:

1. Retrieve all products with the lowest weight (from S2).
2. Retrieve supplier numbers involved in project `J1` (from S2).
3. Retrieve project names where supplier `F1` is involved (from S1).
4. Retrieve colors of products supplied by supplier `F1` (from S2).
5. Retrieve supplier numbers involved in projects `J1` and `J2` (from S2).
6. Retrieve product numbers supplied to a project in Oran by a supplier in Oran.
7. Retrieve project numbers that do not use blue products supplied by a supplier in Tizi Ouzou.

These queries are intended to demonstrate that the global relations can be queried from either site through links, synonyms and views. Use the exact schema and SQL from your implementation to complete each query.

## 9. Data modification tests from the report

### Insert a supplier

The report inserts:

```sql
INSERT INTO Fournisseur
VALUES ('F6', 'Idir', 10, 'Bejaia');
```

The expected demonstration is that the row is routed to the appropriate regional fragment. The report specifically notes Bejaia in `Fournisseur2`.

Verify the global view and the local fragment after insertion.

### Insert a product

The report inserts:

```sql
INSERT INTO Produit
VALUES ('P7', 'boulon', 'noir', 20, 'Batna');
```

The expected demonstration is that the product is split between the vertical fragments: descriptive attributes in `Produit1` and the city attribute in `Produit2`, joined by the product number.

### Increase product prices by 2%

```sql
UPDATE Produit
SET prix = prix * 1.02;
```

Compare the global view and underlying fragment values before and after the update.

### Delete orders with quantity above 1000

```sql
DELETE FROM Commande
WHERE qte > 1000;
```

The report first inserts an order with a quantity above 1000 for testing, then demonstrates the delete behavior through the global view.

## 10. Validation checklist

- [ ] Both site sessions connect to `ORCLPDB`.
- [ ] The local fragments exist on the correct sites.
- [ ] Initial data is present in each fragment.
- [ ] Database links can query the remote schema.
- [ ] Synonyms resolve to the intended remote objects.
- [ ] Global views reconstruct horizontal and vertical fragments correctly.
- [ ] Inserts are routed to the correct fragment(s).
- [ ] Product price updates reach the fragment that stores the price.
- [ ] Deletes reach the fragment that stores the matching order.
- [ ] Distributed queries return consistent results from S1 and S2.

## Key takeaways

TP03 combines the earlier SQL and trigger concepts with distribution. Database links provide remote access, synonyms simplify naming, global views hide fragmentation, and `INSTEAD OF` triggers maintain the underlying fragments when users modify the global relations.
