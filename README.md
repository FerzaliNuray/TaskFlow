# TaskFlow — Secure Task Assignment System

A small educational Flask + SQLite project for a four-person team.

## 1) Run locally

1. Install Python 3.10 or newer.
2. Open this folder in VS Code.
3. Create and activate a virtual environment:

   Windows:
   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   macOS/Linux:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Start the app:
   ```bash
   python app.py
   ```
6. Open http://127.0.0.1:5000

The first registered account becomes **Admin**. Every later account becomes **Member**.
Register at least two accounts in separate browser sessions to test task assignment.

## 2) What works

- Register and login
- Password hashing using Werkzeug's secure password hash functions
- Dashboard task statistics
- Create and assign tasks to team members
- Update task status (To Do / In Progress / Completed)
- Admin and Member roles
- Members can update only tasks assigned to them
- Security event log
- CSRF token check on POST requests
- Parameterized SQL queries
- Jinja autoescaping for user-provided text
- Basic in-memory failed-login throttling

## 3) Four-person project split

- Frontend: templates and `static/style.css`
- Backend: routes and application logic in `app.py`
- Database: SQLite schema and queries in `init_db()` / route functions
- Cybersecurity: review and demonstrate password hashing, CSRF, role checks,
  parameterized SQL, output escaping, session cookie settings and login throttling.

## 4) Important educational limitations

This is a classroom prototype, not a production-ready service. The simple login
throttle resets when the server restarts and is not shared across multiple server
workers. For real deployment, use HTTPS, set a strong random `SECRET_KEY`,
use a persistent rate limiter, add password reset/email verification, audit
administrative actions, and run security tests. Do not publish this development
server directly to the internet.

For HTTPS deployment, set `COOKIE_SECURE=1` and configure a strong `SECRET_KEY`.
