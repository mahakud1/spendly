# Spendly

A simple expense tracker built with **Flask** and **SQLite**, with spending in rupees (₹) in mind. Spendly is a work in progress: it is built step by step from written specs, and the first steps (database, registration, login and logout) are done.

## Status

| Feature | State |
|---|---|
| Landing page, terms and privacy pages | Done |
| SQLite database (users and expenses tables) with demo seed data | Done |
| User registration with hashed passwords | Done |
| Login and logout with signed sessions | Done |
| Profile page | Planned (Step 4) |
| Add, edit and delete expenses | Planned (Steps 7 to 9) |
| Category breakdowns, monthly summaries and date-range filters | Planned |
| Automated tests (`pytest` is already in `requirements.txt`) | Planned |

## Tech stack

- **Backend:** Python 3.10+, Flask 3.1
- **Database:** SQLite, with parameterized queries only
- **Security:** Werkzeug password hashing, Flask signed sessions
- **Frontend:** Jinja2 templates, plain CSS and vanilla JavaScript (no frameworks)
- **Testing:** pytest and pytest-flask

## Getting started

```bash
git clone https://github.com/mahakud1/spendly.git
cd spendly

python -m venv venv
# Windows:      venv\Scripts\activate
# macOS/Linux:  source venv/bin/activate

pip install -r requirements.txt
python app.py
```

Open <http://localhost:5001>.

On the first run the app creates `expense_tracker.db` and seeds a demo account with sample expenses, for local development only:

| Email | Password |
|---|---|
| `demo@spendly.com` | `demo123` |

Set a `SECRET_KEY` environment variable before running anywhere other than your own machine. The built-in default is for development only.

## Project structure

```text
spendly/
├── app.py              # All routes (single file, no blueprints)
├── database/
│   └── db.py           # SQLite helpers: get_db(), init_db(), seed_db(), user queries
├── templates/          # Jinja2 pages; every page extends base.html
├── static/
│   ├── css/            # Stylesheets
│   └── js/             # Vanilla JavaScript
├── .claude/
│   ├── specs/          # One written spec per build step
│   └── commands/       # Claude Code helper commands (create a spec, seed data)
├── CLAUDE.md           # Project conventions and architecture notes
└── requirements.txt
```

## How it is built

Each feature starts as a short spec in `.claude/specs/` (for example `03-login-logout.md`) that lists the routes, database changes and rules. The feature is then implemented on its own branch and merged through a pull request. `CLAUDE.md` records the conventions: Flask only, SQLite only, vanilla JS only, and no database logic inside route functions.

## Roadmap

1. Profile page
2. Add, edit and delete expenses
3. Spending summaries by category and month
4. Filtering by date range
5. Automated tests
