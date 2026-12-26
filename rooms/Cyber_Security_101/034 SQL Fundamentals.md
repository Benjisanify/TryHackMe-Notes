# TryHackMe: SQL Fundamentals
> Room URL: https://tryhackme.com/room/sqlfundamentals
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / SQL‑Database‑CRUD‑Queries‑SQLi‑Prep

## Room Goal
Learn relational database concepts and core Structured Query Language(SQL) syntax. Covers databases, tables, columns, rows, common SQL statements: CREATE / DROP, CRUD operations (SELECT, INSERT, UPDATE, DELETE), WHERE, ORDER BY, GROUP BY clauses, operators and built‑in functions. Hands‑on deployable MySQL lab VM for practicing live SQL queries. Critical prerequisite knowledge before studying **SQL Injection (SQLi)** web vulnerabilities.

## Prerequisites
- Completed **Web Application Basics**
- Understand that web‑applications often store persistent data in backend databases
- Lab: AttackBox + deployable MySQL lab VM (`MACHINE_IP`). Connect to database via MySQL client.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Most web‑applications rely on relational databases to store user accounts, posts, product data etc. SQL is the standard language used to interact with these databases. Mastering SQL fundamentals is mandatory for understanding SQL injection attacks.
- Learning Objectives:
  - Understand relational database core components
  - Connect to a MySQL database instance
  - Work with databases & tables (CREATE, DROP statements)
  - Perform full CRUD operations (SELECT / INSERT / UPDATE / DELETE)
  - Filter, sort and aggregate data with SQL clauses
  - Use comparison / logical operators and common SQL built‑in functions
- Deploy lab VM; prepare to connect MySQL client from AttackBox. Mark task finished.

### Task 2 — Databases 101
**Relational Database Model**: Data organised inside databases → tables → rows & columns.

Key terms:
1. **Database**: Container holding one or more related tables.
2. **Table**: Structured data set; represents one entity (example: `users` table).
3. **Columns (Fields)**: Define data attributes for the table (e.g. `id`, `username`, `password`, `email`). Each column has defined **data‑type** (INT, VARCHAR, DATE etc).
4. **Rows (Records)**: Single complete entry inside table; one user = one row in users‑table.
5. **Primary Key**: Unique identifier column (usually `id`). Every row must have unique primary‑key value, cannot be NULL.

> Visual analogy: Spreadsheet file = Database; individual sheet = Table; Columns = sheet headers; Rows = spreadsheet data‑rows.
- Answer database‑concept knowledge‑check; mark task done.

### Task 3 — SQL
**SQL (Structured Query Language)**: Standard language for communicating with relational databases (MySQL, MariaDB, PostgreSQL, MSSQL).

Connect to lab MySQL instance from AttackBox terminal:
```bash
mysql -h MACHINE_IP -u username -p
```
- `-h` target host IP; `-u` username; `-p` prompt for password.

Important MySQL client commands (not SQL queries, client meta‑commands end with semicolon `;`):
```sql
SHOW DATABASES;          -- List all available databases
USE database_name;       -- Select which database to work with
SHOW TABLES;             -- List tables inside currently selected database
```
> All SQL statements terminate with semicolon `;`. SQL keywords are case‑insensitive convention: write keywords UPPERCASE for readability.
Lab workflow: Connect to lab MySQL server, list databases, select target database, list tables.
- Answer connection‑related lab‑questions; mark task complete.

### Task 4 — Database and Table Statements
Statements for creating / destroying databases and tables.

#### Work with databases
```sql
CREATE DATABASE dbname;     -- Create new empty database
DROP DATABASE dbname;       -- Delete entire database and all its tables/data (destructive!)
USE dbname;                 -- Switch context to use this database
```

#### Work with tables
`CREATE TABLE`: Define table name plus each column name + data‑type + constraints.
```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50),
    password VARCHAR(100),
    join_date DATE
);
```
Common MySQL data‑types:
- `INT`: Whole integer numbers
- `VARCHAR(n)`: Variable‑length text string with max character limit
- `DATE`: `YYYY‑MM‑DD` date format
- `DATETIME`: Date plus timestamp

Drop table (permanent delete):
```sql
DROP TABLE tablename;
```

Inspect table schema (view column definitions):
```sql
DESCRIBE users;
```
Lab workflow: Practice create / drop tables, describe table schema on lab VM.
- Answer table‑definition lab‑questions; mark task finished.

### Task 5 — CRUD Operations
CRUD = four core data manipulation actions: **Create, Read, Update, Delete**.

1. **C — CREATE (INSERT): Add new row‑record into table**
```sql
INSERT INTO users (username,password,join_date)
VALUES ('alice','SecurePass123','2024‑01‑15');
```

2. **R — READ (SELECT): Retrieve / query data rows**
```sql
-- select all columns from table
SELECT * FROM users;

-- select only specific columns
SELECT username,email FROM users;
```
> `*` wildcard = every column. Avoid `SELECT *` in production; explicitly list required columns for performance & security.

3. **U — UPDATE: Modify existing records**
> ⚠️ Always use WHERE clause! Without WHERE this updates **EVERY row in table**!
```sql
UPDATE users SET password='NewPass456' WHERE id=2;
```

4. **D — DELETE: Remove rows from table**
> ⚠️ Without WHERE clause deletes ALL rows in table!
```sql
DELETE FROM users WHERE id=5;
```

> Critical security note: In SQL‑injection scenarios attackers abuse INSERT / UPDATE / DELETE to modify or destroy application database data.
Lab workflow: Execute INSERT, SELECT, UPDATE, DELETE statements against lab tables.
- Answer CRUD lab‑questions; mark task done.

### Task 6 — Clauses
Clauses modify / filter results of SELECT queries.

1. **WHERE**: Filter rows, only return rows matching condition
```sql
SELECT * FROM users WHERE id > 10;
SELECT username FROM users WHERE username='bob';
```

2. **ORDER BY**: Sort returned results; `ASC` ascending(default), `DESC` descending
```sql
SELECT * FROM users ORDER BY join_date DESC;
```

3. **LIMIT**: Restrict number of returned result‑rows
```sql
SELECT * FROM users LIMIT 5;
```

4. **GROUP BY**: Aggregate results grouping on specified column (used together with aggregate functions)
```sql
SELECT country, COUNT(*) FROM users GROUP BY country;
```

5. **HAVING**: Filter aggregated GROUP BY results (works on computed aggregate values; WHERE filters raw rows before aggregation).
```sql
SELECT country,COUNT(*) FROM users GROUP BY country HAVING COUNT(*) > 2;
```

> Difference: `WHERE` filters raw source rows before grouping/aggregation; `HAVING` filters results **after** GROUP‑BY aggregation.
Lab workflow: Combine WHERE / ORDER BY / LIMIT / GROUP BY / HAVING on lab dataset.
- Answer clauses lab‑questions; mark task complete.

### Task 7 — Operators
Comparison & logical operators for WHERE conditions.

**Comparison Operators**
| Operator | Meaning |
|---|---|
| `=` | Equal |
| `!=` / `<>` | Not equal |
| `>` | Greater‑than |
| `<` | Less‑than |
| `>=` | Greater‑or‑equal |
| `<=` | Less‑or‑equal |
| `LIKE` | Pattern text‑match wildcards: `%` any‑chars, `_` single‑char |

Example LIKE pattern matching:
```sql
-- username starts with 'a'
SELECT * FROM users WHERE username LIKE 'a%';
-- username ends with 'z'
SELECT * FROM users WHERE username LIKE '%z';
```

**Logical Operators (combine multiple conditions)**
- `AND`: Both conditions must be true
- `OR`: At‑least one condition true
- `NOT`: Negate condition

Example combined WHERE:
```sql
SELECT * FROM users WHERE id>2 AND country='UK';
SELECT * FROM users WHERE username='alice' OR username='bob';
```
Lab workflow: Write SELECT queries using comparison, LIKE, AND/OR operators.
- Answer operators lab‑questions; mark task finished.

### Task 8 — Functions
Built‑in SQL functions for transforming or aggregating data.

**Aggregate Functions (used with GROUP BY)**
- `COUNT(col)`: Count matching rows
- `SUM(col)`: Sum numeric values
- `AVG(col)`: Calculate average value
- `MAX(col)`: Maximum value
- `MIN(col)`: Minimum value

Example aggregate:
```sql
SELECT COUNT(*) FROM users;
SELECT MAX(id) FROM users;
```

**String‑handling functions**:
- `CONCAT(a,b)`: Concatenate join multiple text‑fields together
- `UPPER()` / `LOWER()`: Change text case

Example string function:
```sql
SELECT CONCAT(username,'‑',email) FROM users;
```
Lab workflow: Execute aggregate and string functions on lab database tables.
- Answer functions lab‑questions; mark task done.

### Task 9 — Conclusion
Recap room topics:
- Relational database structure: Database → Tables → Columns → Rows; Primary‑key unique row identifier.
- Connect MySQL client with `mysql -h host -u user -p`. Meta‑commands: `SHOW DATABASES; USE db; SHOW TABLES; DESCRIBE table;`
- DDL statements: `CREATE DATABASE / CREATE TABLE`, `DROP DATABASE / DROP TABLE`.
- CRUD operations: `INSERT`(Create), `SELECT`(Read), `UPDATE`(Modify — always WHERE!), `DELETE`(Remove — always WHERE!).
- Query clauses: `WHERE` filter rows; `ORDER BY` sort; `LIMIT` restrict result‑count; `GROUP BY` aggregate groups; `HAVING` filter aggregated output.
- Operators: comparison (`=,>,<,!=`), `LIKE` wildcard pattern‑match (`%`, `_`), logical `AND / OR / NOT`.
- Built‑in functions: Aggregate `COUNT, SUM, AVG, MAX, MIN`; string `CONCAT, UPPER, LOWER`.
- Reading‑only conclusion task; mark finished.

## What I Learned
- Relational database hierarchy: Database contains tables; tables are made of columns (schema) and rows (individual records). Primary‑key guarantees unique identification for every row.
- MySQL client connection syntax; important meta‑commands for inspecting databases/tables schema. SQL statements end with semicolon; convention write SQL keywords uppercase for readability.
- DDL: `CREATE` to make databases/tables; `DROP` permanently deletes databases or tables (destructive). `DESCRIBE tablename` shows column definitions and data‑types.
- CRUD operations:
  - `INSERT`: add new rows into table.
  - `SELECT`: read/query data; `*` wildcard selects all columns.
  - `UPDATE` / `DELETE`: **always include WHERE condition**, otherwise statement modifies/deletes every single row in table.
- Clauses:
  - `WHERE` filters raw rows before processing query.
  - `ORDER BY` sort output ASC/DESC; `LIMIT` cap returned row count.
  - `GROUP BY` for aggregating data; `HAVING` filters aggregated results (differs from WHERE).
- Operators: comparison operators; `LIKE` for pattern matching (`%` multi‑char wildcard, `_` single‑char wildcard); logical `AND OR NOT` combine multiple filter conditions.
- Aggregate functions `COUNT, SUM, AVG, MAX, MIN` work with grouped data; string functions like `CONCAT()` combine text values.
> This entire SQL knowledge is foundational for understanding how SQL Injection vulnerabilities work in web‑applications.

## Challenges & Observations
> - Never run UPDATE / DELETE without WHERE clause; you risk destroying entire table data.
> - Difference WHERE vs HAVING: WHERE filters raw input rows; HAVING filters after GROUP‑BY aggregation.
> - `%` matches zero‑or‑more characters in LIKE operator; underscore `_` matches exactly one single character.
> - Avoid `SELECT *` in production code; explicitly name columns you actually require for performance & principle of least exposure.

## Useful Notes
> SQL Fundamentals Cheat‑Sheet
```bash
# Connect to remote MySQL
mysql -h MACHINE_IP -u user -p
```
```sql
-- Meta‑commands
SHOW DATABASES;
USE database_name;
SHOW TABLES;
DESCRIBE tablename;

-- DDL create / drop
CREATE DATABASE testdb;
DROP DATABASE testdb;
CREATE TABLE ... ;
DROP TABLE tablename;

-- CRUD
INSERT INTO table (col1,col2) VALUES ('val1','val2');
SELECT col1,col2 FROM table;
UPDATE table SET col='new' WHERE id=1;
DELETE FROM table WHERE id=1;

-- Clauses
SELECT * FROM users WHERE id>3;
SELECT * FROM users ORDER BY join_date DESC LIMIT 10;
SELECT country,COUNT(*) FROM users GROUP BY country HAVING COUNT(*) > 1;

-- LIKE wildcards
SELECT * FROM users WHERE username LIKE 'a%';

-- Aggregate functions
SELECT COUNT(*),MAX(id) FROM users;
SELECT CONCAT(username,email) FROM users;
```
> Wildcards for LIKE:
> - `%` = zero or more any characters
> - `_` = exactly one single character

## Personal Takeaways
> SQL Fundamentals builds the essential baseline knowledge required to analyse SQL injection vulnerabilities. Many web‑app attacks manipulate backend SQL queries constructed from user‑controlled input. Understanding exactly how SELECT / WHERE / GROUP BY / operators behave lets you predict what an attacker can achieve via SQLi (read data, dump tables, modify or delete records). Always remember that UPDATE and DELETE without WHERE are extremely destructive operations.
