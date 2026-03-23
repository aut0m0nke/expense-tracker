# Flask — Simple Step-by-Step Notes (with Concrete Examples)

## 0) What is Flask?

**Flask is a Python web framework** that helps you build web apps and APIs.

### Mental model (super important)

Flask is basically a **URL → Python function** mapper:

> “When someone visits this URL, run this Python function, and send back what it returns.”

---

## 1) Install Flask

    pip install flask

---

## 2) Smallest Flask App (Hello World)

Create a file named `app.py`:

    from flask import Flask

    app = Flask(__name__)

    @app.route("/")
    def home():
        return "Hello, world!"

### What each part means

- `from flask import Flask`
  Imports the Flask class (the thing that creates the web app).

- `app = Flask(__name__)`
  Creates the Flask application object.

- `@app.route("/")`
  Says: “When user visits `/` (homepage), run the function below.”

- `def home(): return "Hello, world!"`
  The function runs and the returned string becomes the **response** shown in the browser.

---

## 3) Run the Flask Server

From the same folder as `app.py`:

    flask run

You’ll see something like:

    Running on http://127.0.0.1:5000

Open in your browser:

    http://127.0.0.1:5000

---

## 4) Add Another Page (Another Route)

Update `app.py`:

    from flask import Flask

    app = Flask(__name__)

    @app.route("/")
    def home():
        return "Hello, world!"

    @app.route("/about")
    def about():
        return "This is the about page"

Now you can visit:

- http://127.0.0.1:5000/
- http://127.0.0.1:5000/about

✅ You created two URLs that call two different Python functions.

---

## 5) Return HTML (Not Just Plain Text)

    @app.route("/hello")
    def hello():
        return "<h1>Hello from Flask</h1><p>This is HTML.</p>"

Visit:

    http://127.0.0.1:5000/hello

The browser renders the HTML.

---

## 6) Use Variables in the URL

    @app.route("/user/<name>")
    def greet(name):
        return f"Hello, {name}!"

Examples:

- `/user/mayank` → Hello, mayank!
- `/user/alex` → Hello, alex!

✅ `<name>` becomes a **function parameter**.

### Optional: typed variables

    @app.route("/age/<int:n>")
    def show_age(n):
        return f"You are {n} years old"

- `/age/10` works
- `/age/ten` does NOT match the route

---

## 7) Return JSON (Common for APIs)

    from flask import jsonify

    @app.route("/api/data")
    def data():
        return jsonify({
            "name": "Mayank",
            "role": "Engineer",
            "topic": "Flask basics"
        })

Visit:

    http://127.0.0.1:5000/api/data

The browser shows JSON — this is how APIs usually respond.

---

## 8) Full Example App (All Together)

    from flask import Flask, jsonify

    app = Flask(__name__)

    @app.route("/")
    def home():
        return "Hello, world!"

    @app.route("/about")
    def about():
        return "This is the about page"

    @app.route("/hello")
    def hello():
        return "<h1>Hello from Flask</h1>"

    @app.route("/user/<name>")
    def greet(name):
        return f"Hello, {name}!"

    @app.route("/api/data")
    def data():
        return jsonify({
            "status": "ok",
            "message": "Hello JSON!"
        })

Run it:

    flask run

---

## 9) What Flask Is *Not*

Flask is **minimal by design**. It does NOT automatically:

- create a database
- manage authentication or users
- generate UI/frontend code

Those are added later using extensions.

---

## 10) Core Pattern Summary

The key Flask pattern:

    @app.route("/some/path")
    def some_function():
        return "some response"

- Route → URL path
- Function → Python code
- Return value → HTTP response

---

## 11) Key takeaway

If you understand this sentence, you understand Flask basics:

> “When someone hits a URL, Flask runs a Python function and returns the result.”

---

