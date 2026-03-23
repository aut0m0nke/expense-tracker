# Guide 02 — HTML Templates & Jinja2

Flask returns HTML to the browser. Instead of writing HTML as a Python string (messy), Flask uses **template files** — `.html` files that live in the `templates/` folder.

---

## What is HTML?

HTML (HyperText Markup Language) is the language browsers understand. It describes the structure of a page using **tags**:

```html
<h1>This is a heading</h1>
<p>This is a paragraph.</p>
<a href="/login">Click here to log in</a>
```

Tags come in pairs: an opening tag `<h1>` and a closing tag `</h1>`. The content goes between them.

You do not need to learn all of HTML right now. The templates in this project are already written. You just need to understand how they connect to Flask.

---

## Template inheritance — base.html

Open `templates/base.html`. This is the **base template** — a shared layout that every page uses. It contains the navbar and footer that appear on every page.

The key line is:

```html
{% block content %}{% endblock %}
```

This is a **block** — a named placeholder. Other templates can fill it in.

---

## How a page template works

Open `templates/landing.html`. The first line is:

```html
{% extends "base.html" %}
```

This means: "start with everything in `base.html`, then fill in the blocks."

Then:

```html
{% block content %}
  ... all the page-specific HTML ...
{% endblock %}
```

This fills in the `content` block from `base.html`.

**Result:** The browser gets a complete page — navbar from `base.html`, page content from `landing.html`, footer from `base.html`. You never repeat the navbar or footer code.

Think of it like this:

```
base.html = picture frame (navbar + footer)
landing.html = the picture that goes inside the frame
```

---

## Jinja2 — the template language

Jinja2 is the system that lets you put Python data into HTML. It uses two special syntaxes:

### `{{ }}` — output a value

```html
<p>Hello, {{ name }}!</p>
```

If Flask passes `name = "Mayank"`, the browser sees:

```html
<p>Hello, Mayank!</p>
```

### `{% %}` — logic (if, for, block, extends)

```html
{% if error %}
<div class="auth-error">{{ error }}</div>
{% endif %}
```

This only shows the error box if Flask passed an `error` value. You can see this in `templates/login.html` and `templates/register.html`.

```html
{% for expense in expenses %}
<p>{{ expense.amount }} — {{ expense.category }}</p>
{% endfor %}
```

This loops over a list of expenses and renders one `<p>` tag per expense.

---

## How Flask passes data to templates

In `app.py`, `render_template` can take extra keyword arguments:

```python
@app.route("/profile")
def profile():
    username = "Mayank"
    return render_template("profile.html", name=username)
```

Now inside `profile.html`, `{{ name }}` will output `"Mayank"`.

You can pass anything — strings, numbers, lists, dictionaries:

```python
return render_template("profile.html",
    name="Mayank",
    expenses=[...],
    total=12450)
```

---

## `url_for` — generating links safely

In the templates you will see:

```html
<a href="{{ url_for('login') }}">Sign in</a>
```

`url_for('login')` generates the URL for the route whose function is named `login`. Right now that is just `/login`, so it seems pointless — but it is good practice because:

- If you ever change the URL from `/login` to `/auth/login`, you only change it in one place (`app.py`), and all the links update automatically
- It handles edge cases like special characters in URLs

The string you pass to `url_for` must match the **function name** in `app.py`, not the URL path.

---

## `static` files — CSS and JavaScript

```html
<link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}">
```

Files in the `static/` folder (CSS, JavaScript, images) are served directly by Flask. `url_for('static', filename='...')` generates the correct URL for them.

---

## Try it yourself

1. Open `templates/landing.html` in your editor
2. Find the line with `hero-badge` — it says "Personal Finance Tracker [Mayank]"
3. Change "Mayank" to your own name
4. Refresh `http://localhost:5001` in your browser — you should see the change immediately (the server auto-reloads)

Now try adding a variable. In `app.py`, change the landing route:

```python
@app.route("/")
def landing():
    return render_template("landing.html", my_name="Your Name Here")
```

Then in `landing.html`, replace the hardcoded name with `{{ my_name }}`. Refresh and see it work.

---

## Summary

| Concept | What it means |
|---|---|
| HTML | Language browsers use to display pages |
| Template | An `.html` file in the `templates/` folder |
| `{% extends "base.html" %}` | Inherit the shared layout |
| `{% block content %}` | A named slot that child templates fill in |
| `{{ variable }}` | Output a Python value into HTML |
| `{% if %}` / `{% for %}` | Logic inside templates |
| `url_for('function_name')` | Generate a URL from a route function name |

---

**Next: [03-sqlite.md](03-sqlite.md) — storing data in a database**
