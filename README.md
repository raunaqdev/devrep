# devrep: My First Flask App (2019)

A minimal Flask web app, written in 2019 while I was learning Python web development. It follows the opening steps of a "microblog" tutorial: an `app` package that creates the Flask app in `app/__init__.py`, and routes in `app/routes.py` that return a greeting page.

It's kept here as a record of where I started. My current work is in the projects pinned on my profile.

## What it does

- `/` and `/index` return a simple HTML page that greets a hard-coded user.
- The routes were added on a feature branch (`branch1`) and merged with a pull request, which was my first practice with Git branching.

## Run it

```bash
git clone https://github.com/raunaqdev/devrep.git
cd devrep
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install flask
flask --app app run
```

Then open http://127.0.0.1:5000.

## Structure

```
app/
├── __init__.py   # creates the Flask app and imports the routes
└── routes.py     # / and /index
```

## Contact

**Raunaq (Ronny) Singh Dev**: [LinkedIn](https://www.linkedin.com/in/ronnysinghdev) · [GitHub](https://github.com/raunaqdev) · [Portfolio](https://raunaqdev.github.io) · raunaq.dev19@gmail.com
