# BDDR — Travaux pratiques 01, 02 et 03

Documentation for three **Bases de Données Réparties (BDDR)** practical assignments using Oracle SQL.

The repository is intentionally **Markdown-only**: explanations, SQL snippets, terminal commands, checklists, and notes live in `.md` files. No database dumps, screenshots, PDFs, or source-code files are included.

## Contents

| TP | Subject | Main topics |
|---|---|---|
| [TP01 — SQL foundations](docs/TP01-SQL-Fundamentals.md) | Relational schema and SQL queries | Tables, constraints, inserts, joins, aggregates, subqueries, updates and deletes |
| [TP02 — Triggers and auditing](docs/TP02-Triggers-and-Auditing.md) | Automatic transformations and business rules | Row triggers, automatic IDs, propagated updates, validation, logs and auditing |
| [TP03 — Distributed database](docs/TP03-Distributed-Database.md) | Two-site distributed database | Fragmentation, database links, synonyms, global views and `INSTEAD OF` triggers |
| [Oracle setup](docs/ORACLE-SETUP.md) | Environment preparation | SQL Developer, SQL*Plus, connections and useful commands |
| [SQL reference](docs/SQL-REFERENCE.md) | Reusable command reference | Inspection, transactions, trigger and database-link commands |
| [Glossary](docs/GLOSSARY.md) | Key vocabulary | BDDR and Oracle terminology |

## Learning path

1. Start with TP01 to understand the relational schema and how to query it.
2. Continue with TP02 to automate data changes and enforce rules using triggers.
3. Finish with TP03 to distribute fragments across two Oracle sites and expose them through global views.

## Requirements

- Oracle Database (the TP03 report specifies Oracle Database 21c).
- SQL Developer for a graphical SQL worksheet, or SQL*Plus for terminal sessions.
- A working Oracle service and a user with the required privileges.
- For TP03: two schemas/sites, named `S1` and `S2` in the documentation.

> **Important:** These notes document the practical work and provide command patterns. Adapt usernames, passwords, service names, table columns and object names to your own Oracle installation. Never publish real passwords.

## How to use the snippets

SQL blocks are intended to be copied into SQL Developer or SQL*Plus after checking the surrounding explanation. Commands marked **template** contain placeholders and must be adapted.

The reports are the source for the exercises; where an exact command or column definition is not legible in the report, this repository says so rather than pretending it is exact.

## Getting started

Clone the repository:

```bash
git clone https://github.com/TheAbdouIlyes/BDDR-Practical-Works.git
cd BDDR-Practical-Works
```

Read the setup guide, then open the TP files in order. Keep your own experiment notes in Markdown and commit them with descriptive messages.

## Scope and attribution

The documentation is based on the three BDDR practical-work reports supplied for this project. The reports identify the author as Madani Abderrahmane Ilyes, Group 03.

This repository reorganizes their subject matter into readable Markdown documentation; it does not include the original report PDFs.
