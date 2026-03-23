# Guide 04 — HTML Forms & POST Requests

The login and register pages have forms. When a user fills them in and clicks the button, the data needs to reach your Python code. This guide explains how that works.

---

## GET vs POST — two types of requests

Every request a browser makes has a **method**:

- **GET** — "give me a page to look at." The URL is the only input. Used for navigation.
- **POST** — "here is some data, do something with it." The data is sent in the request body, not the URL. Used for forms.

When you type a URL in the browser and press Enter, that is a GET request.
When you fill in a form and click Submit, that is a POST request.

---

## Reading the register form

Open `templates/register.html`. Find the form:

```html
<form method="POST" action="/register">
    <input type="text"     name="name"     ...>
    <input type="email"    name="email"    ...>
    <input type="password" name="password" ...>
    <button type="submit">Create account</button>
</form>
```

- `method="POST"` — send a POST request when submitted
- `action="/register"` — send it to the `/register` URL
- `name="name"` — the key Flask will use to find this field's value

When the user clicks "Create account", the browser sends a POST request to `/register` with the form data attached.

---

## Handling POST in Flask

Right now, the register route in `app.py` only handles GET:

```python
@app.route("/register")
def register():
    return render_template("register.html")
```

To also handle POST, you need to:
1. Add `methods=["GET", "POST"]` to the decorator
2. Check which method was used
3. Read the form data

```python
from flask import Flask, render_template, request, redirect, url_for

@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        # The user submitted the form
        name     = request.form["name"]
        email    = request.form["email"]
        password = request.form["password"]

        # ... save to database, then redirect ...
        return redirect(url_for("login"))

    # The user just visited the page (GET)
    return render_template("register.html")
```

### `request.form`

`request` is a Flask object that contains everything about the incoming request. `request.form` is a dictionary of the submitted form fields, keyed by the `name` attribute from the HTML.

So `request.form["email"]` gives you whatever the user typed in the email field.

### `redirect` and `url_for`

After a successful POST (like registering), you should **redirect** the user to another page instead of rendering HTML directly. This prevents the browser from re-submitting the form if the user refreshes.

```python
return redirect(url_for("login"))
```

This sends the user to the login page. `url_for("login")` generates the URL for the `login` function.

---

## Showing errors back to the user

If the user submits invalid data (e.g. email already taken), you want to show an error message on the same form. Look at `register.html`:

```html
{% if error %}
<div class="auth-error">{{ error }}</div>
{% endif %}
```

To trigger this, pass an `error` variable to the template:

```python
@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        email = request.form["email"]

        # Check if email is already taken
        existing_user = db.execute("SELECT id FROM users WHERE email = ?", (email,)).fetchone()
        if existing_user:
            return render_template("register.html", error="That email is already registered.")

        # ... proceed with registration ...

    return render_template("register.html")
```

---

## The full flow for registration

```
User fills in form and clicks "Create account"
        │
        ▼
Browser sends POST /register  {name: "Mayank", email: "...", password: "..."}
        │
        ▼
Flask calls register() function
        │
        ├─ Validate input (is email already taken? is password long enough?)
        │       └─ If invalid → render register.html with error message
        │
        ├─ Hash the password (never store plain text passwords)
        │
        ├─ INSERT new user into database
        │
        └─ redirect to /login
```

---

## Password hashing — never store plain text

You must **never** store a password as plain text in the database. If your database is ever leaked, all your users' passwords would be exposed.

Instead, store a **hash** — a one-way transformation of the password. Python's `werkzeug` library (already installed) has helpers for this:

```python
from werkzeug.security import generate_password_hash, check_password_hash

# When registering — hash before storing
password_hash = generate_password_hash(password)
# Store password_hash in the database, NOT password

# When logging in — check the hash
is_correct = check_password_hash(stored_hash, entered_password)
# Returns True if the password matches, False otherwise
```

`generate_password_hash` produces a string like `$2b$12$...` — that is what goes in the database.

---

## Try it yourself

1. Open `templates/login.html` and find the form's `method` and `action` attributes
2. Open `templates/register.html` and find all three `name` attributes on the inputs
3. In `app.py`, add a temporary POST handler to the register route that just prints the form data:

```python
@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        print("Name:", request.form["name"])
        print("Email:", request.form["email"])
        return "Got it! (check your terminal)"
    return render_template("register.html")
```

Fill in the form and submit it. Check your terminal — you should see the values printed.

---

## Summary

| Concept | What it means |
|---|---|
| GET request | Browser asking for a page |
| POST request | Browser sending form data |
| `methods=["GET", "POST"]` | Route accepts both types |
| `request.method` | `"GET"` or `"POST"` |
| `request.form["field_name"]` | Value from a submitted form field |
| `redirect(url_for(...))` | Send user to another page after POST |
| `generate_password_hash` | Safely hash a password before storing |
| `check_password_hash` | Verify a password against its hash |

---

**Next: [05-sessions.md](05-sessions.md) — keeping users logged in**
