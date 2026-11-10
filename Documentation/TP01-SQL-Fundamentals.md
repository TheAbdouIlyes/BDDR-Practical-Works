# TP01 — Relational schema and SQL queries

## Goal

TP01 builds a small relational database around factories, suppliers, products and deliveries, then answers a set of SQL questions against it.

The report uses SQL Developer as the interface to Oracle Database.

## 1. Database schema

The report identifies four tables:

- `Usine`: factories.
- `Fournisseur`: suppliers.
- `Produit`: products.
- `Livraison`: deliveries linking a product, a factory and a supplier, with a delivered quantity.

The following definitions reproduce the visible structure from the report. Verify names and constraints against your own SQL script before executing; the email check constraint in the screenshot is not fully legible.

```sql
CREATE TABLE Usine (
    NU    NUMBER PRIMARY KEY,
    NomU  VARCHAR2(30),
    Ville VARCHAR2(30)
);

CREATE TABLE Produit (
    NP      NUMBER PRIMARY KEY,
    NomP    VARCHAR2(30),
    Couleur VARCHAR2(20),
    Poids   NUMBER(6,3) CHECK (Poids > 0)
);

CREATE TABLE Fournisseur (
    NF     NUMBER PRIMARY KEY,
    NomF   VARCHAR2(40),
    Statut VARCHAR2(30),
    Ville  VARCHAR2(30),
    Email  VARCHAR2(50) UNIQUE
);

CREATE TABLE Livraison (
    NP       NUMBER,
    NU       NUMBER,
    NF       NUMBER,
    Quantite NUMBER CHECK (Quantite > 0),
    PRIMARY KEY (NP, NU, NF),
    FOREIGN KEY (NP) REFERENCES Produit(NP),
    FOREIGN KEY (NU) REFERENCES Usine(NU),
    FOREIGN KEY (NF) REFERENCES Fournisseur(NF)
);
```

### Understand the relationships

`Livraison` is the association table. Its composite primary key prevents duplicate rows for the same product/factory/supplier combination. Its foreign keys ensure that each delivery refers to existing records.

```sql
-- Inspect the tables created in your schema.
SELECT table_name
FROM user_tables
ORDER BY table_name;
```

## 2. Insert the initial data

The report inserts sample rows into all four tables. The visible data includes factories in Paris, Sochaux and Lyon; suppliers such as Monroe, Au bon siège and Saint Gobain; and products such as Plaquette, Siège, Pare-brise and Rétroviseur.

Because some values in the report screenshots are difficult to read, use the original SQL from your class material or enter a consistent dataset that satisfies the constraints. Insert parent rows before rows in `Livraison`, because `Livraison` has foreign keys.

Recommended order:

1. Insert into `Usine`.
2. Insert into `Produit`.
3. Insert into `Fournisseur`.
4. Insert into `Livraison`.

```sql
-- Example syntax; replace values with the exact TP dataset.
INSERT INTO Usine (NU, NomU, Ville)
VALUES (1, 'Citroen', 'Paris');

INSERT INTO Produit (NP, NomP, Couleur, Poids)
VALUES (1, 'Plaquette', 'Noir', 0.257);

INSERT INTO Fournisseur (NF, NomF, Statut, Ville, Email)
VALUES (1, 'Monroe', 'Producteur', 'Lyon', 'monroe@example.com');

-- Example relationship row; all referenced IDs must already exist.
INSERT INTO Livraison (NP, NU, NF, Quantite)
VALUES (1, 1, 1, 250);

COMMIT;
```

## 3. Query exercises

The report contains **35 SQL query exercises**. They progress from simple selection to joins, grouping, aggregate functions, nested queries and relational division-style questions.

### Exercises 1–7: basic selection and filtering

1. Display the number, name and city of all factories.
2. Display the number and name of factories located in Sochaux.
3. Count suppliers that supply factory 1 with product 3.
4. Display products whose color is not specified.
5. Display factory names without duplicates, in ascending order.
6. Count factories whose names begin with `C`.
7. Count products whose names contain `s` or `S`.

Useful SQL patterns:

```sql
-- Select specific columns.
SELECT NU, NomU, Ville
FROM Usine;

-- Filter rows.
SELECT NU, NomU
FROM Usine
WHERE Ville = 'Sochaux';

-- Find missing values.
SELECT NP, NomP
FROM Produit
WHERE Couleur IS NULL;

-- Remove duplicates and sort.
SELECT DISTINCT NomU
FROM Usine
ORDER BY NomU;

-- Pattern matching.
SELECT COUNT(*)
FROM Usine
WHERE NomU LIKE 'C%';
```

Remember: SQL uses `IS NULL`, not `= NULL`.

### Exercises 8–17: joins and relational conditions

8. Find the names of suppliers who supply factory 1 with product 3.
9. Find the name and color of products delivered by supplier 2.
10. Find supplier numbers that supply factory 1 with a red product.
11. Find suppliers who supply a factory in Sochaux or Paris with a red product.
12. Find product numbers delivered to a factory by a supplier in the same city as the factory.
13. Find factories that have at least one supplier from a different city.
14. Find suppliers who supply both factories 1 and 2.
15. Find factories that use at least one product available from supplier 3.
16. Find factories supplied only by supplier 3.
17. Find factories that do not receive red products from a Parisian supplier.

A typical join follows the foreign-key relationships through `Livraison`:

```sql
SELECT DISTINCT f.NF, f.NomF
FROM Fournisseur f
JOIN Livraison l ON l.NF = f.NF
JOIN Usine u ON u.NU = l.NU
JOIN Produit p ON p.NP = l.NP;
```

Use `DISTINCT` when the same supplier or factory can appear in multiple matching delivery rows.

For “both” conditions, consider `GROUP BY` with `HAVING COUNT(DISTINCT ...)`. For “only” and “does not” conditions, consider `NOT EXISTS` or carefully constructed `NOT IN` queries.

### Exercises 18–28: aggregates and grouping

18. Count all suppliers.
19. Count products with a specified color.
20. Calculate the average product weight.
21. Calculate the sum of weights of green products.
22. Find the smallest weight among products with a known color.
23. Count products delivered by each supplier, identified by supplier number.
24. Calculate average product weight for each color.
25. Display colors whose average product weight is greater than 10 kg.
26. Count products delivered by a supplier located in Paris.
27. Find the number(s) of the lightest product.
28. Count products delivered by each supplier, identified by supplier name.

Useful patterns:

```sql
SELECT COUNT(*) FROM Fournisseur;

SELECT AVG(Poids) FROM Produit;

SELECT SUM(Poids)
FROM Produit
WHERE Couleur = 'Vert';

SELECT Couleur, AVG(Poids)
FROM Produit
GROUP BY Couleur;

SELECT Couleur
FROM Produit
GROUP BY Couleur
HAVING AVG(Poids) > 10;

-- Returns all tied lightest products.
SELECT NP
FROM Produit
WHERE Poids = (SELECT MIN(Poids) FROM Produit);
```

`COUNT(*)` counts rows. `COUNT(column)` ignores `NULL` values in that column. `WHERE` filters rows before grouping; `HAVING` filters groups after aggregation.

### Exercises 29–33: advanced conditions

29. Find factories that buy from supplier 3 all the products that supplier 3 supplies.
30. List product numbers delivered to all factories in Paris.
31. Find suppliers who supply all factories with the same product.
32. For every factory, show the total quantity delivered; factories with no deliveries must still appear.
33. Find suppliers who supply at least one product supplied by a supplier who supplies at least one red product.

For exercise 32, preserve factories with no delivery using an outer join:

```sql
SELECT u.NU, u.NomU, NVL(SUM(l.Quantite), 0) AS total_quantite
FROM Usine u
LEFT JOIN Livraison l ON l.NU = u.NU
GROUP BY u.NU, u.NomU
ORDER BY u.NU;
```

For “all” conditions, think in terms of double `NOT EXISTS`, or compare the count of matched distinct items with the count of required items. Check carefully whether the exercise means all factories, all Paris factories, or all products from a particular supplier.

### Exercises 34–35: data modification

34. Delete all black products whose numbers are between 1 and 3.
35. Change supplier 4's city to Lyon.

```sql
DELETE FROM Produit
WHERE Couleur = 'Noir'
  AND NP BETWEEN 1 AND 3;

UPDATE Fournisseur
SET Ville = 'Lyon'
WHERE NF = 4;

-- Check the changes before committing.
SELECT * FROM Produit ORDER BY NP;
SELECT * FROM Fournisseur WHERE NF = 4;

COMMIT;
```

## 4. What to verify

- All four tables exist.
- Primary keys reject duplicate identifiers.
- Foreign keys reject deliveries that reference missing factories, suppliers or products.
- `NULL` colors are handled with `IS NULL`.
- Queries using joins do not accidentally duplicate results.
- Aggregate queries group by the correct attributes.
- Exercise 32 includes factories with no deliveries.
- Data changes affect only the intended rows.

## 5. Key takeaways

TP01 establishes the relational foundation used by the later practicals: schema design, integrity constraints, joins, filtering, aggregation and data modification.
