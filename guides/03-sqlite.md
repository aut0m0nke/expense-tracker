# Guide 03 — SQLite & Databases

Right now, if a user registers on Spendly, their information disappears the moment the server restarts. To save data permanently, you need a **database**.

---

## What is a database?

A database is a program that stores data on disk and lets you query it. Think of it as a very powerful spreadsheet.

Data is organized into **tables**. Each table has:
- **Columns** — the fields (like column headers in a spreadsheet)
- **Rows** — the individual records (like rows in a spreadsheet)

For Spendly, you will have two tables:

**users table:**
| id | name | email | password_hash |
|---|---|---|---|
| 1 | Mayank | mayank@example.com | $2b$12$... |
| 2 | Priya | priya@example.com | $2b$12$... |

**expenses table:**
| id | user_id | amount | category | date | description |
|---|---|---|---|---|---|
| 1 | 1 | 4500 | Bills | 2026-03-01 | Electricity |
| 2 | 1 | 320 | Food | 2026-03-02 | Lunch |
| 3 | 2 | 1200 | Transport | 2026-03-03 | Cab |

Notice `user_id` in the expenses table — it links each expense to a user. This is called a **foreign key**.

---

## What is SQLite?

SQLite is a database that lives in a single file on your computer (e.g. `spendly.db`). It is perfect for learning and small projects because:
- No separate server to install or run
- Python has built-in support for it (`import sqlite3`)
- The whole database is just one file you can open, copy, or delete

---

## SQL — the language of databases

SQL (Structured Query Language) is how you talk to a database. Here are the four operations you will use:

### CREATE TABLE — define a table

```sql
CREATE TABLE IF NOT EXISTS users (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    name          TEXT    NOT NULL,
    email         TEXT    NOT NULL UNIQUE,
    password_hash TEXT    NOT NULL
);
```

- `INTEGER PRIMARY KEY AUTOINCREMENT` — SQLite automatically assigns a unique number to each row
- `TEXT NOT NULL` — a text field that cannot be empty
- `UNIQUE` — no two rows can have the same value in this column

### INSERT — add a row

```sql
INSERT INTO users (name, email, password_hash)
VALUES ('Mayank', 'mayank@example.com', 'hashed_password');
```

### SELECT — read rows

```sql
-- Get all users
SELECT * FROM users;

-- Get one user by email
SELECT * FROM users WHERE email = 'mayank@example.com';

-- Get all expenses for user 1, newest first
SELECT * FROM expenses WHERE user_id = 1 ORDER BY date DESC;
```

### UPDATE — change a row

```sql
UPDATE expenses
SET amount = 500, description = 'Updated lunch'
WHERE id = 2;
```

### DELETE — remove a row

```sql
DELETE FROM expenses WHERE id = 2;
```

---

## Using SQLite in Python

Python's built-in `sqlite3` module lets you run SQL from Python code:

```python
import sqlite3

# Open (or create) a database file
conn = sqlite3.connect("spendly.db")

# Run a query
conn.execute("INSERT INTO users (name, email, password_hash) VALUES (?, ?, ?)",
             ("Mayank", "mayank@example.com", "hashed"))

# Save the changes
conn.commit()

# Read results
cursor = conn.execute("SELECT * FROM users")
rows = cursor.fetchall()
for row in rows:
    print(row)

# Close the connection
conn.close()
```

**Important:** Always use `?` placeholders instead of putting values directly into the SQL string. This prevents **SQL injection** — a security attack where a malicious user tricks your database into running unintended commands.

```python
# WRONG — dangerous
conn.execute(f"SELECT * FROM users WHERE email = '{email}'")

# RIGHT — safe
conn.execute("SELECT * FROM users WHERE email = ?", (email,))
```

---

## row_factory — getting results as dictionaries

By default, SQLite returns rows as tuples: `(1, 'Mayank', 'mayank@example.com')`. That means you access data by position: `row[0]`, `row[1]`.

With `row_factory`, rows come back as dictionary-like objects: `row['id']`, `row['name']`, `row['email']`. Much easier to work with.

```python
conn = sqlite3.connect("spendly.db")
conn.row_factory = sqlite3.Row   # ← add this line
```

This is what the comment in `database/db.py` means when it says "row_factory".

---

## What you will write in database/db.py

The file has three stub functions for you to implement:

```python
def get_db():
    # Opens a connection to the database
    # Sets row_factory so results are dict-like
    # Enables foreign keys (so user_id links work correctly)
    # Returns the connection

def init_db():
    # Creates the users and expenses tables
    # Uses CREATE TABLE IF NOT EXISTS so it is safe to run multiple times

def seed_db():
    # Inserts a few sample users and expenses
    # Useful for testing — gives you data to look at without manually adding it
```

You will implement these in Step 1 of the build.

---

## Try it yourself — SQLite in the terminal

You can explore SQLite directly without writing any Python:

```bash
# Open a SQLite shell (creates the file if it doesn't exist)
sqlite3 test.db

# Inside the shell:
CREATE TABLE test (id INTEGER PRIMARY KEY, name TEXT);
INSERT INTO test (name) VALUES ('hello');
SELECT * FROM test;
.quit
```

Then delete `test.db` when you are done — it was just for practice.

---

## Summary

| Concept | What it means |
|---|---|
| Database | Permanent storage for structured data |
| Table | Like a spreadsheet — columns and rows |
| SQLite | A file-based database, built into Python |
| SQL | The language for querying databases |
| `SELECT` | Read rows |
| `INSERT` | Add a row |
| `UPDATE` | Change a row |
| `DELETE` | Remove a row |
| `?` placeholder | Safe way to pass values into SQL |
| `row_factory` | Makes results accessible by column name |
| Foreign key | A column that links to another table's `id` |

---

**Next: [04-forms.md](04-forms.md) — handling user input from HTML forms**
