# TryHackMe: SQLMap: The Basics
> Room URL: https://tryhackme.com/room/sqlmapthebasics
> Date completed: N/A (In‑Progress / Not Completed)
> Difficulty: Easy
> Category: Cyber Security 101 / Web‑Security‑SQLi‑SQLMap‑Automated‑SQL‑Injection

## Room Goal
Introduction to **SQL injection (SQLi)** vulnerability and the industry‑standard automated exploitation tool `sqlmap`. Learn core SQL‑injection concepts, how sqlmap works, key command‑line arguments, and complete hands‑on practical exercise against a vulnerable lab web‑application. Builds upon prior SQL Fundamentals web‑security knowledge.

## Prerequisites
- Completed **SQL Fundamentals**, **Web Application Basics**
- Understand relational databases & basic SQL query syntax
- Lab: AttackBox (sqlmap pre‑installed) + deployable vulnerable target VM (`MACHINE_IP`)

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: SQL injection is one of the most common and critical web‑application vulnerabilities. Attackers manipulate user‑controlled input to alter backend SQL queries. **sqlmap** automates detecting, fingerprinting and exploiting SQL injection flaws.
- Learning Objectives:
  - Understand what SQL injection (SQLi) vulnerability is
  - Learn how the sqlmap automated tool functions
  - Master core sqlmap command‑line parameters
  - Complete hands‑on practical exercise against vulnerable target
- Read introduction text; mark task ready.

### Task 2 — SQL Injection Vulnerability
**What is SQL Injection?**
Occurs when a web‑application inserts **unsanitised user‑supplied input** directly into backend SQL query. An attacker can craft malicious input to modify the logic of the executed SQL statement.

Example vulnerable PHP code snippet:
```php
// UNSAFE: directly concatenates user input into SQL string
$query = "SELECT * FROM users WHERE username = '".$_GET['username']."'";
```

Malicious input example: `' OR 1=1 -- `
This transforms the backend query to:
```sql
SELECT * FROM users WHERE username = '' OR 1=1 -- '
```
- `OR 1=1` always evaluates true, returning **all user table rows**.
- `--` is SQL comment marker, discards remaining original query syntax.

#### Major potential impact of successful SQLi
1. Read arbitrary data from database tables (dump users, credentials)
2. Modify / delete database records
3. In some configurations execute OS‑commands on database server host
4. Access underlying filesystem

> Three main SQLi classes sqlmap can detect:
- In‑band: same HTTP request‑response channel for injection & results
- Error‑based: force database to leak data via error messages
- Boolean‑based blind / Time‑based blind SQLi: No direct output; infer data bit‑by‑bit

- Study SQLi vulnerability background; answer concept‑check questions.

### Task 3 — Automated SQL Injection Tool (sqlmap)
**sqlmap**: Open‑source Python‑driven tool for fully automating SQLi detection and exploitation. Pre‑installed on AttackBox / Kali Linux.

#### Essential core flags
| Flag | Description |
|---|---|
| `-u URL` | Target URL to test (must include vulnerable GET parameter e.g. `?id=1`) |
| `--data` | POST‑request body data for POST‑form SQL injection targets |
| `--batch` | Non‑interactive mode; use default answers for all sqlmap prompts (great for scripting) |
| `--dbs` | Enumerate / list all databases present on DB server |
| `-D <dbname>` | Select target database for further enumeration |
| `--tables` | List tables inside selected database |
| `-T <tablename>` | Select target table |
| `--columns` | List columns of selected table |
| `--dump` | Dump all table content (extract actual stored data/records) |
| `--os-shell` | Attempt to get operating‑system interactive shell (if DB user has sufficient privileges) |

#### Simple GET‑parameter example
```bash
# Test GET‑based SQLi on url with id parameter
sqlmap -u "http://MACHINE_IP/page.php?id=1" --batch
```

#### POST form example (supply POST‑body with `--data`)
```bash
sqlmap -u "http://MACHINE_IP/login.php" --data="username=test&password=test" --batch
```

Typical enumeration workflow with sqlmap:
1. Run scan against vulnerable URL to detect injection point and DB type
2. `--dbs` → list available databases
3. `-D targetdb --tables` → list tables inside database
4. `-D targetdb -T users --columns` → show table columns
5. `-D targetdb -T users --dump` → dump all table records (credentials, flags)

> Important note: sqlmap automates heavy lifting but you still need to understand underlying SQLi concepts to interpret results.
- Review sqlmap arguments and workflow; complete knowledge‑check questions.

### Task 4 — Practical Exercise
Hands‑on lab against deployable vulnerable VM.
Lab workflow steps:
1. Identify vulnerable web‑page with injectable GET / POST parameter on `http://MACHINE_IP`
2. Run initial sqlmap scan to confirm SQL‑injection point and fingerprint database backend
3. Enumerate available databases (`--dbs`)
4. Select relevant database, list tables (`--tables`)
5. Locate interesting table (likely containing flag / user credentials)
6. Dump table contents (`--dump`) to retrieve challenge flag value

> Example skeleton command for lab:
```bash
sqlmap -u "http://MACHINE_IP/vulnerable.php?param=value" --batch --dbs
```
> After finding target database & table proceed with `-D` `-T` `--dump`.

- Perform practical sqlmap enumeration, retrieve challenge flag; mark task complete.

## What I Learned
- **SQL Injection (SQLi)** arises when untrusted user input is directly concatenated into backend SQL query without sanitisation. Malicious input can completely alter query logic.
- Impacts: read sensitive data, modify records, in certain cases execute OS commands. Variants: in‑band, error‑based, boolean‑blind, time‑blind SQL injection.
- **sqlmap** automates detecting and exploiting SQL‑injection flaws.
- Key workflow: detect injection → enumerate databases → enumerate tables → enumerate columns → dump table data.
- Critical arguments: `-u` target URL, `--data` for POST requests, `--batch` for non‑interactive, `--dbs`, `--tables`, `--columns`, `--dump`, `--os‑shell`.
- GET vulnerabilities pass injectable value inside URL query‑string; POST vulnerabilities require supplying request body with `--data`.

## Challenges & Observations
> - sqlmap is powerful automation tool; but you must identify the injectable parameter first, tool cannot find hidden parameters out‑of‑thin‑air.
> - `--batch` flag skips interactive prompts; useful for AttackBox lab environment.
> - `--dump` can generate large output if target table contains many rows.
> - `--os‑shell` only succeeds if database service user has sufficient OS‑level privileges, will fail on many hardened environments.

## Useful Notes
> SQLMap The Basics Cheat‑Sheet
```bash
# Basic GET test
sqlmap -u "http://MACHINE_IP/page.php?id=1" --batch

# POST form test
sqlmap -u "http://MACHINE_IP/login.php" --data="user=test&pass=test" --batch

# Enumerate databases
sqlmap -u "http://MACHINE_IP/page.php?id=1" --batch --dbs

# List tables inside specific database
sqlmap -u "http://MACHINE_IP/page.php?id=1" --batch -D mydatabase --tables

# Dump table contents
sqlmap -u "http://MACHINE_IP/page.php?id=1" --batch -D mydatabase -T users --dump

# Attempt OS shell
sqlmap -u "http://MACHINE_IP/page.php?id=1" --batch --os-shell
```

| Flag | Purpose |
|---|---|
| `-u` | Specify target URL |
| `--data` | POST request body data |
| `--batch` | Use default answers for prompts (non‑interactive) |
| `--dbs` | List all databases |
| `-D` | Select target database |
| `--tables` | List tables in selected database |
| `-T` | Select target table |
| `--columns` | Show table columns |
| `--dump` | Extract table data |
| `--os‑shell` | Try obtaining OS interactive shell |

## Personal Takeaways
> SQL injection remains a high‑severity web vulnerability. sqlmap drastically reduces manual work for exploiting SQLi, however you still need to understand underlying SQL mechanics to validate output and recognise when tool limitations apply. Always remember automation tools are no replacement for manual understanding of the vulnerability class.
row to README progress tracker (status: in‑progress)`
