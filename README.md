# Spendly — Expense Tracker

You are building **Spendly**, a personal expense tracker web app. By the end, a user will be able to:

- Create an account and log in
- Add, edit, and delete expenses
- See a dashboard of their spending by category

This is a real web application — it has a backend (Python/Flask), a database (SQLite), and a frontend (HTML/CSS). You will build it piece by piece.

---

## What you will learn

| Topic | Guide |
|---|---|
| How Flask works — routes, views, running the server | [guides/01-flask.md](guides/01-flask.md) |
| HTML templates and Jinja2 | [guides/02-templates.md](guides/02-templates.md) |
| Databases and SQLite | [guides/03-sqlite.md](guides/03-sqlite.md) |
| HTML forms and handling POST requests | [guides/04-forms.md](guides/04-forms.md) |
| Sessions — keeping users logged in | [guides/05-sessions.md](guides/05-sessions.md) |

**Read the guides in order.** Each one builds on the previous.

---

## Project structure

```
expense-tracker/
├── app.py                  ← The Flask application (you will edit this a lot)
├── database/
│   └── db.py               ← Database helpers (you will write this in Step 1)
├── templates/
│   ├── base.html           ← Shared page layout (navbar, footer)
│   ├── landing.html        ← Home page
│   ├── login.html          ← Login form
│   └── register.html       ← Register form
├── static/
│   ├── css/style.css       ← All the styling (already done for you)
│   └── js/main.js          ← JavaScript (you will add small things here)
├── guides/                 ← Learning guides (start here)
└── requirements.txt        ← Python packages this project needs
```

---

## How to run the app

Make sure your conda environment is active:

```bash
conda activate expense-tracker
```

Then start the server:

```bash
python app.py
```

Open your browser and go to: **http://localhost:5001**

You should see the Spendly landing page. To stop the server, press `Ctrl + C` in the terminal.

---

## The build steps

Once you have read the guides, you will implement the app in these steps:

| Step | What you build | File(s) to edit |
|---|---|---|
| 1 | Database setup — create tables, seed data | `database/db.py` |
| 2 | Wire the database into Flask | `app.py` |
| 3 | Register a new user | `app.py` |
| 4 | Log in / log out | `app.py` |
| 5 | Profile / dashboard page | `app.py`, new template |
| 6 | Add an expense | `app.py`, new template |
| 7 | Edit an expense | `app.py`, new template |
| 8 | Delete an expense | `app.py` |
| 9 | Write tests | new test file |

---

## Start here

**Step 1: Read [guides/01-flask.md](guides/01-flask.md)**

Then run the app and poke around. Look at the files. Ask questions. Then move to the next guide.
