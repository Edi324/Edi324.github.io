# Portfolio Backend — Project Bible

As of 2026-12-21 · Owner: Keki

---

## 1. How to use this doc

This doc is the single source of truth for adding a backend to Keki's portfolio site. Save it in the repo as `docs/project-bible.md` and point Claude (desktop) at it.

**Prompt for Claude (desktop), copy-paste:**

```
Read docs/project-bible.md in this repo fully before doing anything. It is the project bible for adding a backend to my portfolio site.

Your job right now is SETUP ONLY, exactly as described in the sections "Setup steps" and "Repo layout": create the folder structure, the Python virtual environment, requirements.txt, .gitignore entries, .env.example, the app factory with only /api/health, the test fixtures, the Vite dev proxy, and a README section on how to run both servers. Follow the "Rules for Claude" section strictly.

Do NOT write any feature logic (no likes, guestbook, admin, contact code, no SQL schema, no React components). I am writing those myself to learn.

Work on Windows cmd. Before each step, tell me in one line what you are about to do. After setup, run both servers and pytest and confirm they work. End with a short list of what you created and the exact commands I use to start everything.
```

---

## 2. Rules for Claude

Keki is learning backend development with this project. Claude sets up tooling; Keki writes the features.

| Claude may | Claude must not |
| --- | --- |
| Create folders, venv, config files, .gitignore, .env.example | Write route logic, SQL, React components or tests for features |
| Install packages listed in this doc | Add packages, frameworks or an ORM not listed here |
| Explain an error message in plain words | Paste a fixed version of Keki's feature code |
| Point to the right doc page from the Reference index | Rewrite or "clean up" code Keki wrote |
| Give a hint, then a bigger hint if Keki asks | Give the full solution unless Keki says "show me the solution" |

When Keki is stuck: ask what he tried, give one hint, point to one doc link. Explain new terms inline, as if he has never seen them. Keep answers short, in English, in small steps.

---

## 3. Goal and scope

The portfolio site gets a small Python backend with four features. The point is to learn backend, database, auth and email by building them by hand.

| # | Feature | What a visitor or Keki can do | New concept it teaches |
| --- | --- | --- | --- |
| 1 | Like counter | Like a project; see its like count | Backend + database basics, frontend calling an API |
| 2 | Guestbook | Leave a name + message; read approved entries | Handling user input, validation, spam protection |
| 3 | Admin page | Log in; approve or delete guestbook entries; add, edit and remove projects; read contact messages | Login/auth, sessions, protected routes, CRUD |
| 4 | Contact form | Send Keki a message that is saved and emailed | Sending email, rate limiting |

Build order is 1 → 2 → 3 → 4. Each feature is finished (works end to end, has tests) before the next starts.

**Out of scope for now:** user accounts for visitors, comments on projects, analytics, any ORM, any second framework, hosting. Hosting comes after all four features run locally.

---

## 4. Current state and environment

The frontend is finished; the backend does not exist yet. Everything runs locally on a managed work laptop.

| Item | Value |
| --- | --- |
| Repo | `Edi324.github.io`, local path `C:\GitHub\Edi324.github.io` |
| Frontend | React + TypeScript + CSS, built with Vite, already working |
| Backend | none yet; will be Python + Flask |
| Database | none yet; will be SQLite (one file, no server) |
| OS / shell | Windows, cmd (not PowerShell, not WSL) |
| Editor | VS Code |
| Machine | managed work laptop: assume no admin rights, no global installs, no system changes |
| Hosting | not GitHub Pages; decided later (see Hosting) |

**Constraints that apply to every step**

- Install Python packages only inside the project's virtual environment (`.venv`), never globally.
- Use only test data. No company or client data goes into this project.
- No secrets in Git: passwords and keys live in `.env`, which is git-ignored.
- If a step needs admin rights, stop and tell Keki instead of working around it.

**Check first**

- Which Python version is installed? Run `py --version`. Use Python 3.10 or newer.
- Is Node installed and working for the Vite site? Run `node --version` and `npm run dev` in the repo.

---

## 5. Architecture

```
 Browser
   │
   │  http://localhost:5173
   ▼
 ┌──────────────────────────┐
 │ Vite dev server (React)  │  serves the site
 │ port 5173                │
 └────────────┬─────────────┘
              │  every request starting with /api
              │  is forwarded (Vite proxy)
              ▼
 ┌──────────────────────────┐
 │ Flask backend            │  routes: likes, guestbook,
 │ port 5000                │  admin, contact
 └──────┬────────────┬──────┘
        │            │
        ▼            ▼
 ┌────────────┐  ┌─────────────────────┐
 │ SQLite     │  │ SMTP server (email) │  only for the contact form;
 │ instance/  │  │                     │  locally: printed to console
 │ portfolio  │  └─────────────────────┘
 │ .sqlite    │
 └────────────┘
```

**One request, start to finish (like button):**

1. Visitor clicks the heart → React calls `fetch("/api/likes/desktop-pet", { method: "POST" })`.
2. Vite sees `/api` and forwards the request to Flask on port 5000.
3. Flask finds the route for `POST /api/likes/<slug>` and runs its function.
4. The function adds 1 to the count in SQLite and reads the new count.
5. Flask sends back JSON: `{"slug": "desktop-pet", "count": 5}`.
6. React puts the new number on the screen.

**Words used here**

- **Proxy:** a middleman. Vite passes `/api` requests on to Flask, so the browser thinks everything comes from one address. That avoids CORS errors (the browser blocking requests between two different addresses).
- **Route:** an address like `/api/likes`, linked to one Python function.
- **JSON:** the text format the frontend and backend use to send data to each other.

---

## 6. Repo layout

The backend lives in a new `backend/` folder inside the existing repo; the frontend stays where it is. The layout follows the official Flask tutorial, so its pages match this project one to one.

```
Edi324.github.io/
├─ src/                      existing React app (unchanged by setup)
├─ public/
├─ index.html
├─ package.json
├─ vite.config.ts            setup adds the /api proxy here
├─ docs/
│  └─ project-bible.md       this file
└─ backend/
   ├─ .venv/                 Python virtual environment (git-ignored)
   ├─ instance/              SQLite file lives here (git-ignored)
   ├─ portfolio/
   │  ├─ __init__.py         app factory: create_app() + /api/health only
   │  ├─ db.py               Keki writes (feature 1)
   │  ├─ schema.sql          Keki writes (feature 1)
   │  ├─ likes.py            Keki writes (feature 1)
   │  ├─ guestbook.py        Keki writes (feature 2)
   │  ├─ admin.py            Keki writes (feature 3)
   │  └─ contact.py          Keki writes (feature 4)
   ├─ tests/
   │  ├─ conftest.py         setup creates; Keki adds tests
   │  └─ test_health.py      setup creates
   ├─ requirements.txt
   ├─ .env                   real secrets (git-ignored)
   └─ .env.example           same keys, fake values (committed)
```

**What setup creates vs. what Keki writes**

| Created by setup | Written by Keki |
| --- | --- |
| `backend/`, `.venv`, `instance/`, `tests/` folders | `db.py`, `schema.sql` |
| `portfolio/__init__.py` with `create_app()` and one route `GET /api/health` returning `{"status": "ok"}` | Every feature file (`likes.py`, `guestbook.py`, `admin.py`, `contact.py`) |
| `requirements.txt`, `.env.example`, `.gitignore` entries | Registering each feature's blueprint in `create_app()` |
| `tests/conftest.py` with an app fixture and a test client, `tests/test_health.py` | All feature tests |
| Vite proxy in `vite.config.ts`, README run section | All React changes that call the API |

**Words used here**

- **App factory:** a function, `create_app()`, that builds and returns the Flask app. Tests can build a fresh app with a test database.
- **Blueprint:** a group of related routes in its own file, for example all guestbook routes. It gets plugged into the app in `create_app()`.
- **`instance/` folder:** Flask's place for files that belong to this machine only, like the database file.

---

## 7. Setup steps (Windows cmd)

Setup takes 12 steps and ends with both servers running and `/api/health` answering through the Vite site. All commands are for cmd, run from the repo root unless a step says otherwise.

1. **Check the tools.** Run `py --version` (3.10+), `node --version`, `git status` (working tree should be clean).
   Reference: [Using Python on Windows](https://docs.python.org/3/using/windows.html)

2. **Make a branch.**
   ```
   git checkout -b backend-setup
   ```
   Reference: [git checkout](https://git-scm.com/docs/git-checkout)

3. **Create the backend folder and virtual environment.**
   ```
   mkdir backend
   cd backend
   py -m venv .venv
   .venv\Scripts\activate.bat
   ```
   The prompt now starts with `(.venv)`. Every Python command from here runs inside it.
   Reference: [venv](https://docs.python.org/3/library/venv.html), [Flask installation](https://flask.palletsprojects.com/en/stable/installation/)

4. **Write `backend/requirements.txt`** with exactly these packages:
   ```
   flask
   python-dotenv
   flask-limiter
   pytest
   ```
   Then install:
   ```
   py -m pip install -r requirements.txt
   ```
   `python-dotenv` lets Flask read `.env` automatically. `flask-limiter` is for features 2–4.
   Reference: [pip install](https://pip.pypa.io/en/stable/cli/pip_install/)

5. **Write `backend/.env.example`** with these keys and fake values:
   ```
   SECRET_KEY=change-me
   ADMIN_USERNAME=admin
   ADMIN_PASSWORD_HASH=
   MAIL_SERVER=
   MAIL_PORT=587
   MAIL_USERNAME=
   MAIL_PASSWORD=
   MAIL_TO=
   ```
   Copy it to `.env`:
   ```
   copy .env.example .env
   ```
   Generate a real `SECRET_KEY` for `.env`:
   ```
   py -c "import secrets; print(secrets.token_hex(32))"
   ```
   Reference: [secrets module](https://docs.python.org/3/library/secrets.html)

6. **Add to the repo's `.gitignore`:**
   ```
   backend/.venv/
   backend/instance/
   backend/.env
   __pycache__/
   .pytest_cache/
   ```
   Reference: [gitignore](https://git-scm.com/docs/gitignore)

7. **Create `backend/portfolio/__init__.py`** with an app factory, following [Flask tutorial: Application Setup](https://flask.palletsprojects.com/en/stable/tutorial/factory/). It:
   - sets `SECRET_KEY` from the environment
   - sets `DATABASE` to `instance/portfolio.sqlite`
   - creates the `instance` folder if missing
   - has ONE route: `GET /api/health` returning `{"status": "ok"}`

   No other routes.

8. **Start the backend.** From `backend/` with the venv active:
   ```
   flask --app portfolio run --debug
   ```
   Open http://127.0.0.1:5000/api/health — it should show `{"status": "ok"}`.
   Reference: [Flask quickstart](https://flask.palletsprojects.com/en/stable/quickstart/), [Flask CLI and .env](https://flask.palletsprojects.com/en/stable/cli/)

9. **Add the Vite proxy** in `vite.config.ts`: `server.proxy` sends every path starting with `/api` to `http://127.0.0.1:5000`. The React app then calls `/api/...` and the browser never needs CORS settings.
   Reference: [Vite server.proxy](https://vite.dev/config/server-options#server-proxy)

10. **Start the frontend** in a second cmd window from the repo root:
    ```
    npm run dev
    ```
    Open http://localhost:5173/api/health — it should show the same `{"status": "ok"}`.

11. **Set up tests.** Create:
    - `backend/tests/conftest.py` with an `app` fixture (calls `create_app` with `TESTING=True`, a temporary database path, rate limits off, empty `MAIL_SERVER`) and a `client` fixture
    - `backend/tests/test_health.py` checking `/api/health`

    Run from `backend/`:
    ```
    pytest
    ```
    Reference: [Flask tutorial: Test Coverage](https://flask.palletsprojects.com/en/stable/tutorial/tests/), [Testing Flask Applications](https://flask.palletsprojects.com/en/stable/testing/)

12. **Document and commit.** Add a "Running locally" section to the README with the two start commands, then:
    ```
    git add .
    git commit -m "Set up Flask backend skeleton"
    ```

**VS Code:** Ctrl+Shift+P → "Python: Select Interpreter" → pick `backend\.venv`. Then the editor knows about Flask.
Reference: [VS Code Python environments](https://code.visualstudio.com/docs/python/environments)

**Setup is done when:**
- both servers start
- http://localhost:5173/api/health shows `{"status": "ok"}`
- `pytest` passes
- `git status` shows no `.env`, `.venv` or `.sqlite` files

---

## 8. Feature specs

Each feature below is a spec, not code: what it must do, the rules, and how to know it is done. Keki builds them in this order.

### Feature 1: Like counter

- Every project card shows a heart button and its like count.
- Clicking sends a like to the backend; the count updates without a page reload.
- Likes are stored per project, keyed by the project's **slug** (a short URL-safe name like `desktop-pet`). Until feature 3, the slugs come from the project list already in the React code.
- A visitor can like a project once per browser: the frontend remembers liked slugs in `localStorage` and shows the heart as filled.
- The backend limits likes to 10 per minute per IP address, so a script can't spam it.
- An unknown slug is rejected with `404`.

**Done when:** liking survives a page reload and a backend restart, a second click in the same browser does nothing, and tests cover "like increases count" and "unknown slug → 404".

Reference: [Flask tutorial: Define and Access the Database](https://flask.palletsprojects.com/en/stable/tutorial/database/), [MDN: Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch), [MDN: localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)

### Feature 2: Guestbook

- A form with **name** (1–50 characters) and **message** (1–500 characters).
- New entries are saved as **not approved**. Only approved entries are shown publicly, newest first, at most 50.
- Spam protection:
  - a hidden **honeypot** field called `website` (a field humans never see; bots fill it in). If it has any value, the entry is silently dropped.
  - a limit of 3 posts per hour per IP.
- Input is validated on the backend, not only in the form. Bad input gets `400` with a short error message per field.
- Messages are shown as plain text. React escapes text by default; never use `dangerouslySetInnerHTML` for guestbook content.

**Done when:** a valid post is saved but not visible until approved (approval comes in feature 3; until then, flip it by hand in the database), invalid input shows field errors, and tests cover valid post, too-long message, empty name and honeypot.

Reference: [Flask: request data](https://flask.palletsprojects.com/en/stable/quickstart/#accessing-request-data), [Flask-Limiter docs](https://flask-limiter.readthedocs.io/), [MDN: Form validation](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation)

### Feature 3: Admin page

- A page at `/admin` on the site. It shows a login form until Keki is logged in.
- There is exactly one admin. Username and **password hash** (a scrambled version of the password that can't be turned back into it) come from `.env`. The plain password is never stored anywhere.
- Login sets a Flask **session cookie** (a signed cookie that proves who you are on later requests). Logout clears it.
- Every admin API route checks the session first and returns `401` if not logged in.
- Login attempts are limited to 5 per minute per IP.
- The admin can:
  - see pending guestbook entries, approve them, delete any entry
  - add, edit and delete projects (projects move from the React code into the database; existing slugs stay the same so likes keep working)
  - read contact messages, mark them read, delete them

**Done when:** every admin route returns `401` when logged out, the full approve/delete and project CRUD flow works in the browser, and tests cover login success, wrong password and a protected route while logged out.

Reference: [Flask tutorial: Blueprints and Views (auth)](https://flask.palletsprojects.com/en/stable/tutorial/views/), [Flask: Sessions](https://flask.palletsprojects.com/en/stable/quickstart/#sessions), [Werkzeug password hashing](https://werkzeug.palletsprojects.com/en/stable/utils/#module-werkzeug.security), [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

### Feature 4: Contact form

- A form with **name** (1–50), **email** (valid shape, max 254) and **message** (1–2000), plus the same `website` honeypot.
- Every valid message is saved to the database first, then emailed to `MAIL_TO`.
- If sending the email fails, the message is still saved and the visitor still sees "sent". The error is logged for Keki.
- When `MAIL_SERVER` in `.env` is empty, the backend prints the email to the console instead of sending it. That is the local default.
- Limit: 3 messages per hour per IP.

**Done when:** a message shows up in the admin page and in the console (or inbox), invalid input shows field errors, and tests cover valid message, bad email and honeypot. Tests never send real email.

Reference: [Python smtplib](https://docs.python.org/3/library/smtplib.html), [Python email examples](https://docs.python.org/3/library/email.examples.html), [Flask: Logging](https://flask.palletsprojects.com/en/stable/logging/)

---

## 9. Data model

The SQLite database has four tables. Keki writes the `CREATE TABLE` statements in `schema.sql`; this section only says what each table holds.

| Table | Added in | Columns | Notes |
| --- | --- | --- | --- |
| `project_likes` | 1 | `slug` (text, primary key), `count` (integer, starts at 0) | Seeded in `schema.sql` with one row per existing project slug. A slug with no row = unknown project = `404`. |
| `guestbook_entries` | 2 | `id`, `name`, `message`, `approved` (0 or 1, default 0), `created_at` | Public list shows only `approved = 1`. |
| `projects` | 3 | `id`, `slug` (unique), `title`, `description`, `url`, `sort_order`, `created_at` | Replaces the project list in the React code. Adding a project also adds its `project_likes` row. |
| `contact_messages` | 4 | `id`, `name`, `email`, `message`, `is_read` (0 or 1, default 0), `created_at` | Saved before the email is sent. |

There is no users table: the single admin comes from `.env`.

**Rules for all SQL**

- Always use `?` placeholders for values, never build SQL with f-strings or `+`. This blocks **SQL injection** (a visitor typing SQL into a form to run it on your database).
- Dates are stored as ISO text in UTC, for example `2026-12-21T13:05:00Z`.
- `schema.sql` drops and recreates tables, so running `flask --app portfolio init-db` gives a clean database.

Reference: [Python sqlite3](https://docs.python.org/3/library/sqlite3.html), [sqlite3 placeholders](https://docs.python.org/3/library/sqlite3.html#sqlite3-placeholders), [SQLite CREATE TABLE](https://sqlite.org/lang_createtable.html), [SQLBolt](https://sqlbolt.com/) for SQL practice

---

## 10. API contract

All routes start with `/api`, send and receive JSON, and return errors as `{"error": "..."}` or `{"errors": {"field": "..."}}`. This table is the agreement between the React app and Flask.

| Feature | Method | Path | Body | Success | Errors | Login |
| --- | --- | --- | --- | --- | --- | --- |
| Setup | GET | `/api/health` | — | `200 {"status":"ok"}` | — | no |
| 1 | GET | `/api/likes` | — | `200 {"desktop-pet": 4, ...}` | — | no |
| 1 | POST | `/api/likes/<slug>` | — | `200 {"slug": ..., "count": 5}` | `404`, `429` | no |
| 2 | GET | `/api/guestbook` | — | `200 [ {id, name, message, created_at}, ... ]` | — | no |
| 2 | POST | `/api/guestbook` | `{name, message, website}` | `201` | `400`, `429` | no |
| 3 | POST | `/api/admin/login` | `{username, password}` | `200` + session cookie | `401`, `429` | no |
| 3 | POST | `/api/admin/logout` | — | `200` | — | yes |
| 3 | GET | `/api/admin/me` | — | `200 {"username": ...}` | `401` | yes |
| 3 | GET | `/api/admin/guestbook` | — | `200` all entries incl. pending | `401` | yes |
| 3 | POST | `/api/admin/guestbook/<id>/approve` | — | `200` | `401`, `404` | yes |
| 3 | DELETE | `/api/admin/guestbook/<id>` | — | `204` | `401`, `404` | yes |
| 3 | GET | `/api/projects` | — | `200 [ projects ]` | — | no |
| 3 | POST | `/api/admin/projects` | `{slug, title, description, url, sort_order}` | `201` | `400`, `401`, `409` slug taken | yes |
| 3 | PUT | `/api/admin/projects/<id>` | same as POST | `200` | `400`, `401`, `404` | yes |
| 3 | DELETE | `/api/admin/projects/<id>` | — | `204` | `401`, `404` | yes |
| 3 | GET | `/api/admin/messages` | — | `200 [ messages ]` | `401` | yes |
| 3 | POST | `/api/admin/messages/<id>/read` | — | `200` | `401`, `404` | yes |
| 3 | DELETE | `/api/admin/messages/<id>` | — | `204` | `401`, `404` | yes |
| 4 | POST | `/api/contact` | `{name, email, message, website}` | `201` | `400`, `429` | no |

**Status codes used**

| Code | Meaning |
| --- | --- |
| `200` | OK |
| `201` | created |
| `204` | done, nothing to return |
| `400` | bad input |
| `401` | not logged in |
| `404` | not found |
| `409` | conflict (e.g. slug already exists) |
| `429` | too many requests (rate limit) |

Reference: [MDN: HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview), [MDN: HTTP methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods), [MDN: HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status), [Flask: JSON responses](https://flask.palletsprojects.com/en/stable/quickstart/#apis-with-json)

---

## 11. Security and spam protection

The site is public, so every input is treated as hostile. These rules apply to all four features.

| Risk | What it means | Protection in this project |
| --- | --- | --- |
| SQL injection | Someone types SQL into a form and your database runs it | `?` placeholders in every query |
| XSS (cross-site scripting) | Someone posts `<script>` in the guestbook and it runs in other visitors' browsers | React escapes text by default; no `dangerouslySetInnerHTML`; backend length limits |
| Spam bots | Scripts fill every form thousands of times | Honeypot field + Flask-Limiter rate limits |
| Password leak | Someone reads your password from the code or the database | Only a Werkzeug hash in `.env`; `.env` is git-ignored |
| Session theft | Someone steals or fakes your login cookie | Long random `SECRET_KEY`; cookie `HttpOnly` and `SameSite=Lax`; `Secure` once on HTTPS |
| Brute-force login | Trying thousands of passwords | 5 login attempts per minute per IP |
| Secrets in Git | Keys pushed to GitHub by accident | `.env`, `.venv`, `instance/` in `.gitignore`; check `git status` before every commit |

**Making the admin password hash:** with the venv active, run

```
py -c "from werkzeug.security import generate_password_hash; print(generate_password_hash(input('Password: ')))"
```

Paste the output into `ADMIN_PASSWORD_HASH` in `.env`, wrapped in **single quotes** so the `$` signs in the hash stay literal:

```
ADMIN_PASSWORD_HASH='scrypt:32768:8:1$...$...'
```

Reference: [OWASP Top 10](https://owasp.org/www-project-top-ten/), [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html), [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [Flask: Security Considerations](https://flask.palletsprojects.com/en/stable/web-security/)

---

## 12. Testing

Every feature ships with backend tests written in pytest using Flask's test client. A **test client** is a fake browser inside Python that sends requests to the app without starting a server.

- Tests live in `backend/tests/`, one file per feature: `test_likes.py`, `test_guestbook.py`, `test_admin.py`, `test_contact.py`.
- Each test gets a fresh, empty database from the `app` fixture in `conftest.py`. Tests never touch `instance/portfolio.sqlite`.
- Rate limits are switched off in tests (`RATELIMIT_ENABLED = False` in the test config), except in one test per feature that checks the `429`.
- Email is never really sent in tests: `MAIL_SERVER` is empty in the test config, so it goes to the console path.

**Commands (from `backend/`, venv active)**

| Command | Does |
| --- | --- |
| `pytest` | run all tests |
| `pytest tests/test_likes.py` | run one file |
| `pytest -s` | show `print` output |

**Minimum per feature:** one test for the happy path, one per validation rule, one for the honeypot or auth check. The "Done when" lines in Feature specs list them.

Reference: [Flask: Testing Flask Applications](https://flask.palletsprojects.com/en/stable/testing/), [Flask tutorial: Test Coverage](https://flask.palletsprojects.com/en/stable/tutorial/tests/), [pytest: Get Started](https://docs.pytest.org/en/stable/getting-started.html), [pytest fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html), [Flask-Limiter configuration](https://flask-limiter.readthedocs.io/en/stable/configuration.html)

---

## 13. Hosting (later)

Hosting is decided after all four features run locally. Keki wants full control and no GitHub Pages, which points to a small Linux server (VPS).

| Option | What it is | Fits "full control" | Note |
| --- | --- | --- | --- |
| VPS (a rented Linux server) | You install everything yourself: Nginx, Gunicorn, the app | yes | Most learning; you also handle updates and HTTPS |
| Managed Python host (PaaS) | You push code, the host runs it | partly | Less work; check that SQLite gets a persistent disk |

**What changes in production**

- Flask's built-in server is for development only. In production it runs behind **Gunicorn** (a production Python web server) and **Nginx** (serves the built React files and forwards `/api` to Gunicorn).
- The React app is built with `npm run build`; Nginx serves the `dist/` folder.
- HTTPS via Let's Encrypt; then the session cookie gets `Secure`.
- `.env` on the server holds real secrets and a real SMTP account.
- The SQLite file needs a backup (a daily copy is enough at this size).

Open question: which provider and budget. Decide when feature 4 is done.

Reference: [Flask: Deploying to Production](https://flask.palletsprojects.com/en/stable/deploying/), [Flask: Gunicorn](https://flask.palletsprojects.com/en/stable/deploying/gunicorn/), [Flask: Nginx](https://flask.palletsprojects.com/en/stable/deploying/nginx/), [Vite: Building for Production](https://vite.dev/guide/build), [Let's Encrypt: Getting Started](https://letsencrypt.org/getting-started/)

---

## 14. Later: port the backend to Spring Boot

Once all four features work in Flask, rebuilding the backend in Java + Spring Boot is the next learning step. The frontend, the API contract (section 10) and the data model (section 9) stay the same, so only the backend changes. This is a separate project phase; do not start it before feature 4 is done.

**How Flask concepts map to Spring Boot**

| Flask (now) | Spring Boot (later) |
| --- | --- |
| `create_app()` app factory | `@SpringBootApplication` main class |
| Blueprint (`likes.py`) | `@RestController` class (`LikesController.java`) |
| Route `@bp.post("/api/likes/<slug>")` | `@PostMapping("/api/likes/{slug}")` |
| `sqlite3` + raw SQL | `JdbcClient` / `JdbcTemplate` with SQL (or JPA later) |
| `schema.sql` | `src/main/resources/schema.sql` (Spring runs it on start) |
| `.env` + python-dotenv | `application.properties` + environment variables |
| Session login | Spring Security |
| Flask-Limiter | Bucket4j or a filter |
| pytest + test client | JUnit 5 + MockMvc |
| `flask run` | `mvnw.cmd spring-boot:run` |

**Getting started (Windows cmd)**

1. Check Java: `java --version` (Spring Boot 3 needs Java 17+; JDK 21 is already installed for LTVM).
2. Generate a project at [start.spring.io](https://start.spring.io): Maven, Java, dependencies **Spring Web**, **JDBC API**, **Spring Security**, **Validation**. Add the SQLite JDBC driver (`org.xerial:sqlite-jdbc`) to `pom.xml` by hand.
3. Unzip it to `backend-spring/` in the repo.
4. Run it: `mvnw.cmd spring-boot:run` (the Maven wrapper; no Maven install needed).
5. Point the Vite proxy at Spring's port (8080 by default) instead of 5000.

Reference: [Spring Initializr](https://start.spring.io), [Spring guide: Building a RESTful Web Service](https://spring.io/guides/gs/rest-service), [Spring guide: Accessing Relational Data using JDBC](https://spring.io/guides/gs/relational-data-access), [Spring guide: Securing a Web Application](https://spring.io/guides/gs/securing-web), [Spring guide: Testing the Web Layer](https://spring.io/guides/gs/testing-web), [Spring Boot reference docs](https://docs.spring.io/spring-boot/index.html)

---

## 15. Reference index

Where to look for each topic. Official docs first; ask Claude only after these.

| Topic | Where |
| --- | --- |
| Python on Windows | [docs.python.org/3/using/windows.html](https://docs.python.org/3/using/windows.html) |
| Virtual environments | [docs.python.org/3/library/venv.html](https://docs.python.org/3/library/venv.html) |
| Flask: start here | [Quickstart](https://flask.palletsprojects.com/en/stable/quickstart/) |
| Flask: full worked example (closest to this project) | [Tutorial](https://flask.palletsprojects.com/en/stable/tutorial/) |
| Flask: app factory | [Tutorial: Application Setup](https://flask.palletsprojects.com/en/stable/tutorial/factory/) |
| Flask: database | [Tutorial: Define and Access the Database](https://flask.palletsprojects.com/en/stable/tutorial/database/) |
| Flask: blueprints + login | [Tutorial: Blueprints and Views](https://flask.palletsprojects.com/en/stable/tutorial/views/) |
| Flask: CLI, `.env` | [Command Line Interface](https://flask.palletsprojects.com/en/stable/cli/) |
| Flask: testing | [Testing Flask Applications](https://flask.palletsprojects.com/en/stable/testing/) |
| Flask: security | [Security Considerations](https://flask.palletsprojects.com/en/stable/web-security/) |
| Flask: deploying | [Deploying to Production](https://flask.palletsprojects.com/en/stable/deploying/) |
| Rate limiting | [Flask-Limiter](https://flask-limiter.readthedocs.io/) |
| Password hashing | [Werkzeug security](https://werkzeug.palletsprojects.com/en/stable/utils/#module-werkzeug.security) |
| SQLite from Python | [sqlite3](https://docs.python.org/3/library/sqlite3.html) |
| SQL syntax | [sqlite.org/lang.html](https://sqlite.org/lang.html) |
| SQL practice | [SQLBolt](https://sqlbolt.com/) |
| Sending email | [smtplib](https://docs.python.org/3/library/smtplib.html), [email examples](https://docs.python.org/3/library/email.examples.html) |
| pytest | [Get Started](https://docs.pytest.org/en/stable/getting-started.html), [Fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html) |
| Vite proxy | [server.proxy](https://vite.dev/config/server-options#server-proxy) |
| Calling the API from React | [MDN: Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) |
| How HTTP works | [MDN: HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) |
| Status codes | [MDN: HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) |
| Web security basics | [OWASP Top 10](https://owasp.org/www-project-top-ten/), [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/) |
| Git | [git-scm.com/docs](https://git-scm.com/docs) |
| VS Code + Python | [Python environments in VS Code](https://code.visualstudio.com/docs/python/environments) |
| Spring Boot (later) | [start.spring.io](https://start.spring.io), [spring.io/guides](https://spring.io/guides) |
