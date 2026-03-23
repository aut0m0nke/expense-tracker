# Guide 01 — Flask Basics

## Before we start — why Flask at all?

You already know Python. So a fair question is: why not just write a Python script that does everything?

Let's think about what a website actually needs to do. When someone visits `spendly.com/login`, a lot has to happen:

1. **Listen for incoming connections.** Your program needs to sit and wait, 24/7, for someone to connect to it over the internet. A normal Python script runs top to bottom and exits. A web server never exits — it just keeps waiting.

2. **Understand HTTP.** When a browser connects, it does not just say "give me the login page." It sends a formatted message called an **HTTP request** that looks like this:
    ```
    GET /login HTTP/1.1
    Host: spendly.com
    Accept: text/html
    ...
    ```
    Your program has to read this raw text, parse it, and figure out what the browser is asking for.

3. **Route the request to the right code.** Once you know the browser wants `/login`, you need to run the right Python function for that URL — and not any other. For example, the login page needs to check if the email and password are correct. The register page needs to create a new user. The profile page needs to fetch that user's expenses from the database. Each URL has completely different work to do. Your program needs to look at the URL, decide which chunk of code is responsible for it, and call that code. With dozens of pages, this routing logic gets complicated fast.

4. **Build and send a response.** After your code runs, you need to send back a properly formatted HTTP response — the right headers, the right status code, the HTML content — all in the exact format the browser expects.

5. **Handle many users at once.** If two people visit the site at the same time, your server needs to handle both requests simultaneously without one blocking the other.

You *could* write all of that from scratch in Python. People did, before libraries like Flask existed. It took hundreds of lines of low-level networking code just to get a single page working — and that was before you wrote a single line of your actual app.

Flask handles all five of those things for you. The only thing you write is step 3 — *what should happen when someone visits this URL*. Everything else is taken care of.

That is what "plumbing" means. Flask is the pipes. You just turn on the taps.

> **Why Flask specifically, and not something else?**
>
> There are other options. **Django** is the most popular Python web framework — it is bigger, more opinionated, and comes with more built-in features (user authentication, admin panel, etc. all included out of the box). **FastAPI** is newer and great for building APIs. Flask sits in the middle: small, simple, and flexible. It does not make many decisions for you, which makes it a great first framework to learn. Once you understand Flask, picking up Django or FastAPI is much easier.

> **What is HTTP?**
>
> HTTP (HyperText Transfer Protocol) is the language browsers and servers use to talk to each other. Every time you visit a website, your browser sends an HTTP request and the server sends back an HTTP response. You do not need to learn the details of HTTP right now — Flask handles it. But it is good to know the word, because you will see it everywhere.

---

## The big picture — who does what?

Before you write a single line of code, it helps to understand that building a website involves three completely different jobs. They are done by three different technologies, and they run in two different places.

```
YOUR COMPUTER (the server)          USER'S BROWSER (the client)
─────────────────────────           ───────────────────────────
Flask (Python)                      HTML  — structure
  └─ receives requests              CSS   — appearance
  └─ talks to the database          JavaScript — behaviour
  └─ sends back HTML
```

Let's go through each one.

---

### Backend vs frontend — the most important dividing line

Before going further, you need to know these two words because you will hear them constantly.

**Backend** = everything that runs on the server, hidden from the user.
**Frontend** = everything that runs in the browser, visible to the user.

In this project:

| File / Folder | Backend or Frontend? | Why |
|---|---|---|
| `app.py` | Backend | Python, runs on the server, user never sees it |
| `database/db.py` | Backend | Python, talks to the database, runs on the server |
| `database/spendly.db` | Backend | The database file, lives on the server |
| `templates/*.html` | Both | Written on the server by Flask, but sent to and displayed by the browser |
| `static/css/style.css` | Frontend | Sent to and applied by the browser |
| `static/js/main.js` | Frontend | Sent to and run by the browser |

The `database/` folder is pure backend. The user never sees it, never touches it, never knows it exists. It is just Python code that opens a file on your computer and reads or writes data to it.

---

### Flask — the brain (runs on the server)

Flask is the backend framework. It receives requests and decides what to do with them. But Flask does not talk to the database directly — it calls your Python functions, which talk to the database.

Here is the actual chain of responsibility:

```
Browser
  └─► Flask (app.py)         receives the request, calls the right function
        └─► Your code        the function in app.py runs
              └─► database/db.py    your code calls get_db() to open a connection
                    └─► spendly.db  the actual database file is read or written
```

Flask's job stops at "call the right function." What that function does — including whether it talks to a database at all — is entirely up to you. Flask does not know or care about `database/db.py`. You write the function, you decide what it does.

This is why the `database/` folder is separate from `app.py`. They are two different responsibilities:

- `app.py` — routing. Which URL maps to which function.
- `database/db.py` — data. How to open the database, create tables, read and write rows.

Your route functions in `app.py` will import and call the functions from `database/db.py`. That is the only connection between them.

A concrete example of what the login route will eventually look like:

```python
# app.py
from database.db import get_db

@app.route("/login", methods=["GET", "POST"])
def login():
    email    = request.form["email"]
    password = request.form["password"]

    db   = get_db()               # your function — opens the database
    user = db.execute(            # your code — queries the database
        "SELECT * FROM users WHERE email = ?", (email,)
    ).fetchone()

    if user and check_password_hash(user["password_hash"], password):
        session["user_id"] = user["id"]
        return redirect(url_for("profile"))

    return render_template("login.html", error="Invalid email or password.")
```

Flask handled the routing — it received the POST request to `/login` and called this function. Your code handled everything else — opening the database, running the query, checking the password, setting the session, deciding what to return.

### Flask as a router — and what happens on the way back

A good way to think about Flask: it is a router. Incoming request arrives, Flask looks at the URL, calls the right function. That is the inbound direction.

On the way back, it is simpler than you might think. Your function just `return`s something — and whatever it returns, Flask sends directly to the browser. There is no special Flask function you call to "update the user" or "send a response." You just return.

```
Inbound:   Browser → Flask → your function()
Outbound:  your function() returns something → Flask sends it → Browser
```

What can your function return? For this entire project, you will only ever use two things:

- `return render_template("some_page.html")` — sends an HTML page to the browser
- `return redirect(url_for("some_function"))` — tells the browser to go to a different URL

That is genuinely it. Every single route you write in this project will end with one of those two lines. The rule of thumb is simple:

- Showing a page? → `render_template`
- Done with an action, move the user somewhere? → `redirect`

For example:
- User visits `/login` → show the login form → `render_template("login.html")`
- User submits the login form, password is correct → send them to their profile → `redirect(url_for("profile"))`
- User submits the login form, password is wrong → show the login form again with an error → `render_template("login.html", error="Wrong password")`
- User adds an expense → save it, then send them back to their profile → `redirect(url_for("profile"))`

> **Are there other things a function can return?**
>
> Yes, but you will not need them here. `return "hello"` sends plain text — only useful for quick testing. There is also `return jsonify(...)` which sends JSON data instead of HTML — that is used when building APIs (where the browser is not a human looking at a page, but another program consuming data). For Spendly, every route either shows a page or redirects. You will not go beyond those two.

That's it. Your function does its work — queries the database, checks a password, saves a new expense — and then returns one of those things. Flask takes the return value and sends it to the browser.

> **Wait — so my Python function has to return HTML? Do I need to know HTML to write Python functions?**
>
> No. This is the key insight. You never write HTML inside your Python functions. Look at the return statements above — you are not writing `return "<html><body>..."`. You are writing `return render_template("login.html")`.
>
> `render_template` takes the name of an HTML file that already exists in the `templates/` folder, and returns it. Your Python function just says *which* template to use. The HTML itself lives in a separate file, written separately.
>
> So the division of labour is:
>
> - **Python function** — pure logic. Check the password. Query the database. Decide what to do. Pure Python, no HTML knowledge needed.
> - **Template file** — pure structure. What the page looks like. No Python logic, just HTML.
>
> The only place they meet is `render_template("login.html", error="Wrong password")` — your Python function can pass data (like an error message) to the template, and the template decides where and how to display it.
>
> This separation is intentional. It means you can work on your Python logic without touching HTML, and someone else can work on the HTML without touching Python. In Guide 02 you will see exactly how templates work.

So the full picture for the login route:

```
1. Browser sends POST /login with email + password
2. Flask receives it, calls login()
3. login() opens the database, checks the password
4. If wrong → return render_template("login.html", error="Wrong password")
              Flask sends the login page back with an error message shown
5. If correct → return redirect(url_for("profile"))
               Flask tells the browser: go to /profile
6. Browser goes to /profile, Flask calls profile(), and the cycle repeats
```

Flask never appears in the browser. The user never sees Python code. Flask's only output is whatever your function returns — usually an HTML page or a redirect.

---

### HTML — the structure (runs in the browser)

HTML is what Flask sends to the browser. It describes the *structure* of the page — what elements exist and in what order.

```html
<h1>My Expenses</h1>
<p>Total this month: ₹12,450</p>
<ul>
  <li>Electricity — ₹4,500</li>
  <li>Groceries — ₹3,200</li>
</ul>
```

This is valid HTML. A browser can display it. But it will look completely plain — black text on a white background, default font, no layout. HTML alone has no visual style.

---

### CSS — the appearance (runs in the browser)

CSS is what makes the page look good. It controls colours, fonts, spacing, layout, and everything visual.

The file `static/css/style.css` in this project is already written for you — 531 lines of CSS that give Spendly its clean, polished look. You do not need to write any CSS for this project. But it is useful to know what it does: it takes the plain HTML that Flask sends and makes it look like a real product.

CSS has no logic. It cannot talk to a database. It just says things like: "make all `<h1>` tags use this font" or "give this button a green background."

---

### JavaScript — the behaviour (runs in the browser)

JavaScript is code that runs inside the browser, after the page has loaded. It handles things that happen without a full page reload — like showing a confirmation dialog before deleting an expense, or updating a total as you type.

The file `static/js/main.js` in this project is currently empty. You will add small things to it later. For now, know that JavaScript is optional — you can build a fully working app without it. Flask handles all the real logic; JavaScript just adds polish.

---

### So what does Flask actually send?

When you visit `http://localhost:5001/`, Flask runs the `landing()` function, which calls `render_template("landing.html")`. This combines the HTML template with any data from Python and produces a complete HTML string. That string is what gets sent to the browser.

The browser then:
1. Reads the HTML and builds the page structure
2. Sees the `<link>` tag pointing to `style.css` — fetches it and applies the styles
3. Sees the `<script>` tag pointing to `main.js` — fetches it and runs it

Flask's job is done the moment it sends the HTML. Everything after that happens in the browser, without Flask being involved at all.

---

### A concrete example with Spendly

Here is how the profile page will work once you build it:

| Step | Who does it | What happens |
|---|---|---|
| User visits `/profile` | Flask | Receives the request |
| | Flask | Checks the session — is this user logged in? |
| | Flask | Queries the database for this user's expenses |
| | Flask | Builds an HTML page with the expense data filled in |
| | Flask | Sends the HTML to the browser |
| Browser receives HTML | Browser/HTML | Displays the page structure |
| Browser fetches CSS | Browser/CSS | Applies colours, fonts, layout |
| Browser fetches JS | Browser/JS | Adds any interactive behaviour |

Flask is involved in exactly one step: building and sending the HTML. The rest is the browser's job.

> **So Flask and CSS never talk to each other directly?**
>
> Correct. Flask sends HTML. The HTML file contains a line that tells the browser where to find the CSS file. The browser fetches the CSS separately, on its own. Flask does not know or care what the CSS does — it just serves the file when the browser asks for it.

> **What if I want to show different styles based on the user's data — like a red total if they overspent?**
>
> That is where Flask and CSS meet in the middle. Flask decides *which* CSS class to apply (e.g. `class="over-budget"`), and CSS defines what that class looks like (e.g. red text). Flask handles the logic; CSS handles the appearance. They cooperate without directly talking to each other.

---

You are going to run a real website on your own computer right now. Not a fake one. A real one that opens in your browser.

Let's do that first, and understand it second.

---

## Step 1 — Run the app

Open your terminal. Make sure you are in the `expense-tracker` folder. Then run:

```bash
python app.py
```

You should see something like:

```
 * Running on http://127.0.0.1:5001
 * Debug mode: on
```

Now open your browser and go to:

```
http://localhost:5001
```

You should see the Spendly landing page. **You just ran a website on your own computer.**

To stop the server at any time, press `Ctrl + C` in the terminal.

---

## Step 2 — What just happened?

When you ran `python app.py`, Python started a program that sits and waits. It waits for your browser to ask for a page.

When you typed `http://localhost:5001` in the browser, the browser sent a message to that waiting program: *"give me the page at `/`"*.

The program received that message, ran some Python code, and sent back an HTML page. The browser displayed it.

That waiting program is called a **web server**. Flask is the tool that makes it easy to write one in Python.

> **Wait — my browser talks to my own computer?**
>
> Yes. `localhost` literally means "this computer." Your browser and your Flask server are both running on your laptop, talking to each other. This is completely normal during development. When you eventually deploy a real website, Flask runs on a computer in a data centre somewhere, and your browser talks to that instead. The mechanics are identical — only the address changes.

---

## Step 3 — Is `app.py` a special name?

No. `app.py` is not a magic name. Flask does not care what the file is called.

You could rename it `server.py` and run `python server.py` and everything would work exactly the same. In the real world, you will see Flask projects using all kinds of names — `app.py`, `main.py`, `server.py`, `wsgi.py`. This project uses `app.py` because it is the most common convention for small Flask projects, and conventions are useful — they make it easier for other developers to find their way around your code.

> **Do real companies use `python app.py` to run their websites?**
>
> No. `python app.py` is only for development — running the app on your own machine while you build it. In production (a real live website that people use), you would use a proper production web server like **Gunicorn** or **uWSGI** that is built to handle thousands of users at once. For this project, `python app.py` is exactly the right tool.

> **Do real projects keep everything in one file like this?**
>
> Not for long. Bigger projects split routes across multiple files — one file for user-related routes, one for expense routes, one for admin routes, etc. For now, one file is perfect. You will naturally feel when a project outgrows it — when scrolling through `app.py` starts to feel painful, that is the signal to split it up.

---

## Step 4 — Open app.py

Now open `app.py` in your editor. Here it is in full:

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def landing():
    return render_template("landing.html")

@app.route("/register")
def register():
    return render_template("register.html")

@app.route("/login")
def login():
    return render_template("login.html")

# ... more routes below ...

if __name__ == "__main__":
    app.run(debug=True, port=5001)
```

We are going to go through this top to bottom. Take it one piece at a time.

---

## Step 5 — The import line

```python
from flask import Flask, render_template
```

You have seen `import` before in Python. This just loads two things from the Flask library:
- `Flask` — the main class that creates your web server
- `render_template` — a helper that loads an HTML file and returns it (more on this in Guide 02)

> **Why do I have to import things? Shouldn't Python just know about Flask?**
>
> Python only loads what you ask for. This keeps programs fast and explicit — you can look at the top of any file and immediately know what it depends on. If Python loaded everything automatically, you would have no idea where `Flask` or `render_template` came from.

---

## Step 6 — Creating the app

```python
app = Flask(__name__)
```

This creates your web server and stores it in a variable called `app`.

`__name__` is a special Python variable that always contains the name of the current file. You don't need to think about it — just always write `Flask(__name__)` and move on. Every Flask app starts with this exact line.

> **Why is the variable called `app`? Does it have to be?**
>
> No, it can be called anything. `server = Flask(__name__)` would work fine. But `app` is the universal convention — every Flask tutorial, every Stack Overflow answer, every real project uses `app`. If you call it something else, you will confuse yourself and anyone else reading your code. Stick with `app`.

---

## Step 7 — Your first route

```python
@app.route("/")
def landing():
    return render_template("landing.html")
```

This is the most important concept in Flask. It is called a **route**.

A route answers one question: **when someone visits this URL, what Python function should run?**

Here, the answer is: when someone visits `/` (the homepage), run the `landing` function.

Now look at what the `landing` function does:

```python
def landing():
    return render_template("landing.html")
```

It calls `render_template("landing.html")`. Let's break that down word by word.

- `render_template` is a function that Flask gives you. You imported it at the top of `app.py`.
- You pass it a filename — `"landing.html"`.
- Flask looks for that file inside the `templates/` folder. So it opens `templates/landing.html`.
- It reads the contents of that file — which is just HTML text.
- It returns that HTML text back to your `landing` function.
- Your `landing` function returns it to Flask.
- Flask sends it to the browser.
- The browser reads the HTML and displays the page.

That is every step. Nothing is hidden. Open `templates/landing.html` in your editor right now — what you see in that file is exactly what Flask reads and sends.

Let's verify this is real. With the server running, visit:

```
http://localhost:5001/
```

You see the landing page. The connection is direct:

```
URL /  →  function landing()  →  file templates/landing.html  →  what you see in the browser
```

> **What is the `/` in the URL?**
>
> Every URL has a path — the part after the domain name. `http://localhost:5001/login` has the path `/login`. `http://localhost:5001/` has the path `/`, which just means the root — the homepage. It is the same `/` you see at the start of every other path.

---

## Step 8 — More routes

```python
@app.route("/register")
def register():
    return render_template("register.html")

@app.route("/login")
def login():
    return render_template("login.html")
```

Same pattern. Visit these in your browser:

- `http://localhost:5001/register` → shows the register form
- `http://localhost:5001/login` → shows the login form

Each URL has exactly one function. Each function returns one HTML file.

> **Does the function name have to match the URL?**
>
> No. The function `login` handles the URL `/login` here, but that is just because the developer chose matching names for clarity. You could write `@app.route("/login")` above a function called `def banana():` and it would work. But matching names make the code much easier to read — so always try to name your function after what it does.

---

## Step 9 — What is that `@` symbol?

```python
@app.route("/")
def landing():
    ...
```

The `@app.route("/")` line is called a **decorator**. It is a way of attaching extra information to a function.

You do not need to understand how decorators work internally right now. Just read it as: *"the function below handles requests to this URL."*

> **What happens if two routes have the same URL?**
>
> Flask will use whichever one it finds first and ignore the second. This is a bug — you would have a route that can never be reached. Flask will actually print a warning in the terminal if this happens. The fix is simple: make sure every route has a unique URL.

---

## Step 10 — A route with a variable in the URL

Look further down in `app.py`:

```python
@app.route("/expenses/<int:id>/edit")
def edit_expense(id):
    return "Edit expense — coming in Step 8"
```

The `<int:id>` part means: this part of the URL is a variable. Flask will pull it out and pass it to the function.

Try it. Visit:

```
http://localhost:5001/expenses/42/edit
```

You see the placeholder text. Now try:

```
http://localhost:5001/expenses/7/edit
```

Same result — because the function doesn't use `id` yet. But Flask did extract `42` and `7` from the URL and passed them in. Later, when you build the edit page, you will use that number to look up the right expense in the database.

Try visiting:

```
http://localhost:5001/expenses/hello/edit
```

Flask returns a 404 error. That is because `int:` means "this must be a whole number." `hello` is not a number, so Flask rejects it.

> **Why not just put the expense data in the URL directly, like `/expenses/edit?amount=500`?**
>
> You could — that is called a query string, and Flask supports it too. But `/expenses/42/edit` is cleaner and more standard for identifying a specific resource. The `42` is the ID of the expense in the database. Once you have the ID, you can look up everything else. You do not need to put the amount or category in the URL.

---

## Step 11 — The last line

```python
if __name__ == "__main__":
    app.run(debug=True, port=5001)
```

`app.run(...)` is what actually starts the server. The `if` condition around it means: only start the server when you run this file directly with `python app.py`. If another file imports `app.py` (like your tests will later), the server does not start automatically.

`debug=True` gives you two things:
- If you edit and save a Python file, the server restarts automatically — no need to stop and re-run it
- If something crashes, you see a detailed error in the browser instead of a blank page

`port=5001` is the number in the URL (`localhost:5001`). It is just an address that tells your computer which program should receive the request. Port `5001` has no special meaning — it was just chosen to avoid conflicts with other common programs. If you changed it to `5002`, you would visit `http://localhost:5002` instead.

> **What happens if I forget `debug=True`?**
>
> The server still runs, but you lose two things: auto-restart (you have to stop and re-run `python app.py` every time you change a file) and detailed error pages (you just see a generic "500 Internal Server Error" with no clue what went wrong). Always use `debug=True` during development. Just never use it on a production server — it exposes too much information about your code to the outside world.

---

## Step 12 — Try changing something

The server is running. Open `app.py`. Find the logout route:

```python
@app.route("/logout")
def logout():
    return "Logout — coming in Step 3"
```

Change the text to something else:

```python
return "Hello! This is the logout page."
```

Save the file. Because `debug=True`, the server restarts automatically. Now visit:

```
http://localhost:5001/logout
```

You should see your new text. Change it back when you are done.

---

## What you now know

- Running `python app.py` starts a web server on your computer
- `localhost` means your own computer — not the internet
- `app.py` is just a convention — the file can be named anything
- `python app.py` is for development only — production uses a proper server like Gunicorn
- A **route** connects a URL to a Python function
- `@app.route("/some-url")` is how you define a route
- The function name does not have to match the URL, but it should
- URL parameters like `<int:id>` let one route handle many different URLs
- `debug=True` makes development easier — auto-restart and detailed errors
- Never use `debug=True` on a live production server

---

**One thing to notice before moving on:** the routes return HTML files — but where do those files come from, and how do they work? That is what Guide 02 covers.

**Next: [02-templates.md](02-templates.md)**
