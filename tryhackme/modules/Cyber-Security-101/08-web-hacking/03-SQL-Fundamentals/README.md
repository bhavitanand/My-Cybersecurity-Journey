<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-cyber-security-101-08-web-hacking-03-sql-fundamentals.svg" alt="SQL Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: SQL Fundamentals

**Path:** Web Hacking  
**Module Type:** Theory + Hands-on (Database Fundamentals)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/sqlfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/sqlfundamentals-1785241453087.png" width="110" alt="SQL Fundamentals room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/sqlfundamentals"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room introduces **databases and SQL** from a cybersecurity perspective.

It covers:
- Database fundamentals (tables, rows, keys)  
- Relational vs Non-relational databases  
- SQL syntax and commands  
- CRUD operations  
- Clauses, operators, and functions  

It builds the foundation required for understanding:
- SQL Injection (SQLi)  
- Backend data manipulation  
- Database-driven applications  

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Importance of databases | ✔ |
| 2 | Databases 101 | Types, tables, keys | ✔ |
| 3 | SQL | DBMS & query language | ✔ |
| 4 | Database & Tables | Creation & structure | ✔ |
| 5 | CRUD | Data operations | ✔ |
| 6 | Clauses | Filtering & grouping | ✔ |
| 7 | Operators | Logical conditions | ✔ |
| 8 | Functions | Data manipulation | ✔ |
| 9 | Conclusion | Wrap-up | ✔ |

---

# Key Concepts Covered (Module-Level)

- Relational vs Non-relational databases  
- Tables, rows, columns  
- Primary & Foreign keys  
- SQL syntax and query structure  
- CRUD operations  
- Data filtering (WHERE, LIKE, etc.)  
- Aggregation and grouping  
- Logical and comparison operators  
- SQL functions (COUNT, SUM, etc.)  

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Database")
    n1("Tables")
    n2("Rows and columns")
    n3("Primary and foreign keys")
    n4("SQL query")
    n5("Create, read, update, delete")
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n4 --> n5
    n5 --> n1
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c3
    class n2 c5
    class n3 c5
    class n4 c0
    class n5 c2
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((SQL Fundamentals))
    Introduction
      Importance of databases
    Databases 101
      Types, tables, keys
    SQL
      DBMS & query language
    Database & Tables
      Creation & structure
    CRUD
      Data operations
    Clauses
      Filtering & grouping
    Operators
      Logical conditions
    Functions
      Data manipulation
    Conclusion
      Wrap-up
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Databases 101

**Room Objective:**  
Understand database types and structure.

---

### Key Learning

- Databases store structured data  
- Two main types:
  - Relational (structured, tables)  
  - Non-relational (flexible, NoSQL)  
- Data is stored as:
  - Tables → Rows → Columns  
- Keys define relationships and uniqueness  

---

### Q1: Variable format data?

Non-relational database  

> [!NOTE]
> **Explanation:**  
> NoSQL handles flexible, unstructured data formats.

---

### Q2: Structured format data?

Relational database  

> [!NOTE]
> **Explanation:**  
> SQL databases enforce schema → consistent structure.

---

### Q3: Record representation?

row  

> [!NOTE]
> **Explanation:**  
> Each entry in a table is stored as a row.

---

### Q4: Link between tables?

foreign key  

> [!NOTE]
> **Explanation:**  
> Connects one table to another.

---

### Q5: Unique record identifier?

primary key  

> [!NOTE]
> **Explanation:**  
> Ensures each record is uniquely identifiable.

---

### Common Struggles

> [!WARNING]
> - Confusing relational vs NoSQL  
> - Not visualizing tables (rows/columns)  
> - Mixing up primary vs foreign keys  

---

## Task 3: SQL

**Room Objective:**  
Understand SQL and DBMS.

---

### Key Learning

- DBMS = interface between user and database  
- SQL = language to interact with databases  
- Used for:
  - Querying  
  - Inserting  
  - Updating  
  - Deleting data  

---

### Q1: Interface between user & DB?

DBMS  

> [!NOTE]
> **Explanation:**  
> Software layer that manages database interaction.

---

### Q2: Query language?

SQL  

> [!NOTE]
> **Explanation:**  
> Used to manipulate relational databases.

---

### Common Struggles

> [!WARNING]
> - Confusing DBMS vs database  
> - Treating SQL as a programming language (it’s query-based)  

---

## Task 4: Database and Table Statements

**Room Objective:**  
Learn how to create and manage databases/tables.

---

### Key Learning

Core commands:

| Command | Purpose |
|--------|--------|
| CREATE DATABASE | Create DB |
| SHOW DATABASES | List DBs |
| USE | Select DB |
| CREATE TABLE | Create table |
| SHOW TABLES | List tables |
| DESCRIBE | View schema |
| ALTER | Modify table |
| DROP | Delete DB/table |

---

### Important Commands

Create DB

CREATE DATABASE thm_bookmarket_db;

List DBs

SHOW DATABASES;

Select DB

USE thm_bookmarket_db;

Create Table

CREATE TABLE book_inventory (
  book_id INT AUTO_INCREMENT PRIMARY KEY,
  book_name VARCHAR(255),
  publication_date DATE
);

---

### Q1: Flag database?

THM{575a947132312f97b30ee5aeebba629b723d30f9}

> [!NOTE]
> **Explanation:**  
> Found using `SHOW DATABASES`.

---

### Q2: Flag in task_4_db?

THM{692aa7eaec2a2a827f4d1a8bed1f90e5e49d2410}

> [!NOTE]
> **Explanation:**  
> Used:
- `USE task_4_db`
- `SHOW TABLES`

---

### Common Struggles

> [!WARNING]
> - Forgetting to `USE` database  
> - Syntax errors in CREATE TABLE  
> - Not understanding schema structure  

---

## Task 5: CRUD Operations

**Room Objective:**  
Learn core data manipulation operations.

---

### Key Learning

| Operation | SQL Command |
|----------|------------|
| Create | INSERT |
| Read | SELECT |
| Update | UPDATE |
| Delete | DELETE |

---

### Example

SELECT * FROM books;

---

### Q1: MITM tool?

Wi-Fi Pineapple  

> [!NOTE]
> **Explanation:**  
> Filtered using SELECT queries on description.

---

### Q2: Shared category?

USB attacks  

> [!NOTE]
> **Explanation:**  
> Both tools categorized under USB-based attacks.

---

### Common Struggles

> [!WARNING]
> - Mixing SELECT vs INSERT  
> - Forgetting WHERE (dangerous in UPDATE/DELETE)  
> - Not filtering results properly  

---

## Task 6: Clauses

**Room Objective:**  
Filter and organize query results.

---

### Key Learning

| Clause | Purpose |
|-------|--------|
| DISTINCT | Remove duplicates |
| GROUP BY | Group data |
| ORDER BY | Sort data |
| HAVING | Filter grouped results |

---

### Q1: Distinct categories?

6  

> [!NOTE]
> **Explanation:**  
> Used DISTINCT on category column.

---

### Q2: First tool (ASC)?

Bash Bunny  

> [!NOTE]
> **Explanation:**  
> Sorted alphabetically ascending.

---

### Q3: First tool (DESC)?

Wi-Fi Pineapple  

> [!NOTE]
> **Explanation:**  
> Sorted descending order.

---

### Common Struggles

> [!WARNING]
> - Confusing WHERE vs HAVING  
> - Forgetting ASC/DESC  
> - Not understanding grouping  

---

## Task 7: Operators

**Room Objective:**  
Use logic and comparisons in queries.

---

### Key Learning

Logical:
- AND, OR, NOT  

Pattern:
- LIKE  

Range:
- BETWEEN  

Comparison:
- =, !=, <, >, <=, >=  

---

### Q1: Multi-tool device?

Flipper Zero  

> [!NOTE]
> **Explanation:**  
> Filtered using category + description.

---

### Q2: Category ≥ 300?

RFID cloning  

> [!NOTE]
> **Explanation:**  
> Used `amount >= 300`.

---

### Q3: Network tool < 100?

Lan Turtle  

> [!NOTE]
> **Explanation:**  
> Filtered using category + amount.

---

### Common Struggles

> [!WARNING]
> - Mixing AND vs OR  
> - Incorrect LIKE syntax  
> - Not combining conditions properly  

---

## Task 8: Functions

**Room Objective:**  
Manipulate and aggregate data.

---

### Key Learning

String:
- CONCAT  
- LENGTH  
- SUBSTRING  

Aggregate:
- COUNT  
- SUM  
- MAX  
- MIN  

---

### Q1: Longest name?

USB Rubber Ducky  

> [!NOTE]
> **Explanation:**  
> Used LENGTH + ORDER BY DESC.

---

### Q2: Total sum?

1444  

> [!NOTE]
> **Explanation:**  
> Used SUM(amount).

---

### Q3: Names (non-zero ending)?

Flipper Zero & iCopy-XS  

> [!NOTE]
> **Explanation:**  
> Used:
- SUBSTRING  
- GROUP_CONCAT  

---

### Common Struggles

> [!WARNING]
> - Not knowing when to use functions  
> - Confusing aggregate vs string functions  
> - Forgetting GROUP BY with aggregation  

---

# Tools / Technologies Used in This Module

- MySQL  
- SQL (Structured Query Language)  
- TryHackMe AttackBox  

---

# Commands, Syntax & Patterns to Remember

Database

CREATE DATABASE name;  
SHOW DATABASES;  
USE name;  

Tables

CREATE TABLE name (...);  
SHOW TABLES;  
DESCRIBE table;  

CRUD

INSERT INTO table VALUES (...);  
SELECT * FROM table;  
UPDATE table SET ... WHERE ...;  
DELETE FROM table WHERE ...;  

Filtering

WHERE  
LIKE  
BETWEEN  

Sorting

ORDER BY ASC/DESC  

Aggregation

COUNT()  
SUM()  
MAX()  
MIN()  

---

# Reflection

This module builds a critical foundation:

> **Most applications = database-backed systems**

Key takeaways:

- SQL is everywhere (apps, logs, SIEMs)  
- Poor query handling → SQL Injection  
- Data relationships = attack surface  
- Filtering & querying = core analyst skill  

This directly connects to:

- SQL Injection exploitation  
- SOC log querying  
- DFIR database analysis  
- Threat hunting using structured data
