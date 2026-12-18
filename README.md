# app.py
from flask import Flask, session, request, redirect, render_template_string
import random

app = Flask(__name__)
app.secret_key = "any-random-text-works-here"  # needed to remember each player's game

# This is the web page (HTML). The {{ ... }} parts get filled in by Python.
PAGE = """
<!doctype html>
<html>
<head>
  <title>Guess the Number</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body { font-family: sans-serif; background: #1e1e2e; color: #fff;
           display: flex; justify-content: center; padding-top: 60px; }
    .box { background: #2b2b40; padding: 30px 40px; border-radius: 16px;
           text-align: center; max-width: 340px; }
    input, button { font-size: 18px; padding: 10px; border-radius: 8px; border: none; }
    input { width: 90px; text-align: center; }
    button { background: #7c5cff; color: #fff; cursor: pointer; }
    .msg { font-size: 20px; margin: 20px 0; min-height: 28px; }
  </style>
</head>
<body>
  <div class="box">
    <h1>🎯 Guess the Number</h1>
    <p>I'm thinking of a number from 1 to 100.</p>
    <div class="msg">{{ message }}</div>

    {% if won %}
      <form method="post">
        <button name="restart" value="1">Play again</button>
      </form>
    {% else %}
      <form method="post">
        <input type="number" name="guess" min="1" max="100" autofocus required>
        <button>Guess</button>
      </form>
    {% endif %}

    <p>Guesses so far: {{ tries }}</p>
  </div>
</body>
</html>
"""


def new_game():
    session["number"] = random.randint(1, 100)
    session["tries"] = 0
    session["message"] = "Make your first guess!"
    session["won"] = False


@app.route("/", methods=["GET", "POST"])
def home():
    if "number" not in session:
        new_game()

    if request.method == "POST":
        if "restart" in request.form:
            new_game()
        else:
            guess = int(request.form["guess"])
            session["tries"] += 1
            if guess < session["number"]:
                session["message"] = f"{guess} is too low. Try higher!"
            elif guess > session["number"]:
                session["message"] = f"{guess} is too high. Try lower!"
            else:
                session["message"] = f"🎉 Yes! It was {guess}!"
                session["won"] = True
        return redirect("/")

    return render_template_string(
        PAGE,
        message=session["message"],
        tries=session["tries"],
        won=session["won"],
    )


if __name__ == "__main__":
    app.run(debug=True)
