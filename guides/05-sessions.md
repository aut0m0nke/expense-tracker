# Guide 05 — Sessions & Login State

After a user logs in, how does the app remember who they are on the next page? HTTP (the protocol browsers use) is **stateless** — each request is independent, with no memory of previous requests. Sessions solve this.

---

## The problem

Imagine you log in at `/login`. Flask checks your email and password — correct! Now you go to `/profile`. Flask receives a brand new request. It has no idea who you are. You would have to log in again on every single page.

This is obviously not how websites work. The solution is **sessions**.

---

## What is a session?

A session is a small piece of data stored on the server (or in a signed cookie) that persists across requests. Flask gives each browser a unique session, identified by a **session cookie**.

Here is how it works:

```
1. User logs in → Flask stores user_id in the session
2. Browser stores a session cookie (a small token)
3. User visits /profile → browser sends the cookie automatically
4. Flask reads the cookie, finds the session, gets user_id
5. Flask looks up the user in the database → knows who they are
```

The cookie is just a key. The actual data (user_id) lives on the server side.

---

## Using sessions in Flask

```python
from flask import session

# Store something in the session (e.g. after login)
session["user_id"] = 1

# Read from the session
user_id = session.get("user_id")   # Returns None if not set

# Remove from the session (e.g. on logout)
session.pop("user_id", None)
# or clear everything:
session.clear()
```

`session` behaves like a Python dictionary. You can store any value in it.

---

## Secret key — required for sessions

Flask sessions are stored in a **signed cookie** — the data is encoded and signed so the user cannot tamper with it. To sign the cookie, Flask needs a secret key.

You must add this to `app.py`:

```python
app.secret_key = "some-random-secret-string"
```

In a real production app, this would be a long random string stored in an environment variable (not hardcoded). For development, any string works.

Without a secret key, Flask will raise an error the moment you try to use `session`.

---

## The full login flow

```python
from flask import request, redirect, url_for, session, render_template
from werkzeug.security import check_password_hash

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        email    = request.form["email"]
        password = request.form["password"]

        # Look up the user in the database
        db = get_db()
        user = db.execute("SELECT * FROM users WHERE email = ?", (email,)).fetchone()

        # Check: does the user exist? Is the password correct?
        if user is None or not check_password_hash(user["password_hash"], password):
            return render_template("login.html", error="Invalid email or password.")

        # Success — store user_id in the session
        session["user_id"] = user["id"]
        return redirect(url_for("profile"))

    return render_template("login.html")
```

---

## The logout flow

```python
@app.route("/logout")
def logout():
    session.clear()                    # Remove everything from the session
    return redirect(url_for("landing"))
```

---

## Protecting pages — login required

Some pages (like `/profile` or `/expenses/add`) should only be accessible to logged-in users. Check the session at the start of those routes:

```python
@app.route("/profile")
def profile():
    if "user_id" not in session:
        return redirect(url_for("login"))   # Not logged in → send to login

    # Logged in — get the user's data
    db = get_db()
    user = db.execute("SELECT * FROM users WHERE id = ?", (session["user_id"],)).fetchone()
    expenses = db.execute("SELECT * FROM expenses WHERE user_id = ?", (session["user_id"],)).fetchall()

    return render_template("profile.html", user=user, expenses=expenses)
```

This pattern — check session, redirect if missing — is something you will repeat on every protected route.

---

## Showing the logged-in user's name in the navbar

Once you have sessions working, you can pass the user's name to `base.html` so the navbar can show "Hi, Mayank" instead of "Sign in".

One way to do this is with Flask's `g` object and a `before_request` hook — but that is more advanced. For now, just pass the user to each template individually.

---

## Try it yourself

1. Add `app.secret_key = "dev-secret-key"` to `app.py`
2. Add a temporary route to test sessions:

```python
@app.route("/test-session")
def test_session():
    session["test"] = "hello"
    return "Session set! Now visit /read-session"

@app.route("/read-session")
def read_session():
    value = session.get("test", "nothing stored yet")
    return f"Session value: {value}"
```

3. Visit `/test-session`, then `/read-session`. You should see "hello".
4. Open a new incognito window and visit `/read-session` — you should see "nothing stored yet" because it is a different browser session.

---

## Summary

| Concept | What it means |
|---|---|
| HTTP is stateless | Each request is independent by default |
| Session | Server-side storage tied to a browser via a cookie |
| `session["key"] = value` | Store data in the session |
| `session.get("key")` | Read from the session (None if missing) |
| `session.clear()` | Remove all session data (logout) |
| `app.secret_key` | Required for Flask to sign session cookies |
| Login check | `if "user_id" not in session: redirect(...)` |

---

## You are ready to build

You now understand all the concepts you need. Here is the order to implement things:

1. **`database/db.py`** — write `get_db()`, `init_db()`, `seed_db()`
2. **`app.py`** — call `init_db()` on startup, wire `get_db()` into routes
3. **Register** — handle POST `/register`, hash password, insert user
4. **Login / Logout** — handle POST `/login`, set session; GET `/logout`, clear session
5. **Profile page** — protect with session check, show user's expenses
6. **Add expense** — form + POST handler + INSERT into database
7. **Edit expense** — pre-fill form with existing data + POST handler + UPDATE
8. **Delete expense** — GET handler + DELETE from database
9. **Tests** — write pytest tests for each route

Take it one step at a time. Run the server after each step and test it in the browser before moving on.

Good luck!
