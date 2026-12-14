# Expense & Budget Tracker

A Flask-based personal finance application for recording expenses and income, planning monthly budgets, tracking savings goals and viewing financial summaries.

## Features
- User registration, login and logout
- Dashboard with monthly income, expenses, balance and category chart
- Add and delete expenses; category, date and payment method fields
- Record income
- Create and monitor monthly category budgets
- Create savings goals and update saved amounts
- Category-wise monthly reports and CSV export

## Technology
Python 3.8+, Flask, Flask-SQLAlchemy, Flask-Login, Flask-Bcrypt, MySQL (PyMySQL), Bootstrap, Chart.js.

## Run locally
1. Install Python 3.8 or newer.
2. Open a terminal in this project folder.
3. Create and activate a virtual environment:
   - Windows: `python -m venv venv` then `venv\Scripts\activate`
4. Install packages: `pip install -r requirements.txt`
5. Copy `.env.example` to `.env`.
6. For the easiest first run, leave `DATABASE_URL=sqlite:///budget_tracker.db`. The database is created automatically.
7. Run: `python run.py`
8. Open `http://127.0.0.1:5000` and register an account.

## Use MySQL
Create a database using MySQL Workbench or the MySQL command line, then update `.env`:
`DATABASE_URL=mysql+pymysql://budget_user:your_password@localhost/budget_db`
Use your own database username and password. Restart the application. The SQL schema is provided in `database.sql`.

## Task reference
https://www.freeinternships.in/blog/

## Notes
This is a functional learning-project starter. The included working pages cover the core finance workflow. Advanced features in the internship checklist, such as recurring-expense automation, full PDF/Excel report generation, editing existing expenses, automated alerts, automated test coverage and cloud deployment, still require additional implementation before claiming the full specification is complete.
