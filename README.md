# GreenLeaf Microfinance – Secure Lending Portal

A hardened demo of a microfinance lending portal built with Flask and SQLite. It shows server hardening, two fixed vulnerabilities (broken access control and SQL injection), log-based attack detection with a live alerts dashboard, and deployment to a free host.

| | |
|---|---|
| **Client** | GreenLeaf Microfinance Cooperative (fictional) |
| **Author** | Anas Zia – Cyber Security Intern |
| **Live demo** | https://manaszia.pythonanywhere.com |
| **Demo video** | `<PASTE UNLISTED YOUTUBE LINK HERE>` |
| **Repository** | https://github.com/anuszia11-cmyk/greenleaf-updated-ver |

> **Demo only.** All borrower data is fictional. Do not enter real personal or financial information.

---

## 1. Features

- User registration and login with **bcrypt**-hashed passwords
- Borrower dashboard and `/borrower/<id>` detail page
- **Access control (IDOR fix):** a logged-in borrower can only open their own record; anything else returns **403 Forbidden**
- **SQL injection fix:** `/search?name=` uses parameterized queries
- **JSON security logging** to `app.log` (failed logins, blocked IDOR attempts, suspected SQL injection)
- **Alerts dashboard** at `/alerts`, which auto-refreshes every 10 seconds
- Security headers and hardened session cookies (`HttpOnly`, `SameSite=Lax`, `Secure` on HTTPS)

## 2. Project structure

```
.
├── app.py              # Flask application
├── init_db.py          # Creates the SQLite DB and loads 10 sample borrowers
├── requirements.txt
├── templates/          # Jinja2 templates (login, register, dashboard, borrower, search, 403)
├── static/
│   └── alerts.html     # Alerts dashboard (fetches /alerts.json every 10 s)
├── tests/              # pytest tests (IDOR and SQL injection)
└── docs/               # IDOR report, screenshots, systemd unit, detection script
```

> Adjust the tree above to match your actual folders before submitting.

## 3. Run locally

```bash
python -m venv venv
# Windows:  venv\Scripts\activate      Linux/macOS:  source venv/bin/activate
pip install -r requirements.txt
python init_db.py
flask run
```

Open http://127.0.0.1:5000.

**Environment variables (all optional locally):**

| Variable | Purpose | Default |
|---|---|---|
| `SECRET_KEY` | Signs session cookies | `dev-only-change-me` (**never use in production**) |
| `DATABASE` | SQLite file path | `./greenleaf.db` |
| `LOG_DIR` | Folder for `app.log` and `alerts.json` | `/var/log/microfinance` on Linux, `./logs` on Windows |
| `ALERTS_FILE` | Path to `alerts.json` | `<LOG_DIR>/alerts.json` |
| `IN_APP_ALERTS` | `1` = the app writes alerts itself (use where no systemd service can run) | `0` |
| `SESSION_COOKIE_SECURE` | `1` = send cookies over HTTPS only | `0` |

Run the tests with:

```bash
pytest
```

---

## 4. Deployment steps (PythonAnywhere free tier)

1. **Push the code** to GitHub (public repository).
2. **Create a free account** at pythonanywhere.com. The username becomes the URL (`manaszia.pythonanywhere.com`).
3. **Get the code onto the server.** Open a **Bash console** (Consoles → Bash):
   ```bash
   cd ~
   git clone https://github.com/anuszia11-cmyk/greenleaf-updated-ver.git
   ```
   (Alternative: upload a zip on the Files tab and `unzip` it.)
4. **Create the virtualenv and install dependencies** (use the same Python version as the web app):
   ```bash
   cd ~/greenleaf-updated-ver
   mkvirtualenv --python=/usr/bin/python3.13 greenleaf-env
   pip install -r requirements.txt
   python init_db.py
   mkdir -p ~/logs
   ```
5. **Create the web app:** Web tab → *Add a new web app* → *Manual configuration* → choose the Python version.
6. **Set paths on the Web tab:**
   - Source code: `/home/manaszia/greenleaf-updated-ver`
   - Working directory: `/home/manaszia/greenleaf-updated-ver`
   - Virtualenv: `/home/manaszia/.virtualenvs/greenleaf-env`
   - Force HTTPS: **Enabled**
7. **Edit the WSGI file** (`/var/www/manaszia_pythonanywhere_com_wsgi.py`):
   ```python
   import sys, os

   project = "/home/manaszia/greenleaf-updated-ver"
   if project not in sys.path:
       sys.path.insert(0, project)

   os.environ["SECRET_KEY"] = "<64-character random string>"
   os.environ["LOG_DIR"] = "/home/manaszia/logs"
   os.environ["IN_APP_ALERTS"] = "1"
   os.environ["SESSION_COOKIE_SECURE"] = "1"

   from app import app as application
   ```
   Generate the secret with `python -c "import secrets; print(secrets.token_hex(32))"`. **Never commit the real key to GitHub.**
8. **Reload** the web app and open the URL.
9. To update later: `cd ~/greenleaf-updated-ver && git pull`, then Reload.

> **Free-tier note:** PythonAnywhere free accounts cannot run systemd services or always-on background processes. On the VM, detection runs as `microdetect.service`. On PythonAnywhere, the same events are written to `alerts.json` directly by the app (`IN_APP_ALERTS=1`), so the dashboard works the same way. Free apps must also be extended every 3 months from the Web tab.

---

## 5. Hardening checklist

### Server (Ubuntu 22.04 VM)

- [ ] Ubuntu 22.04 installed and fully updated (`apt update && apt upgrade`)
- [ ] UFW enabled; only ports **22, 80, 443** allowed, all other incoming denied
- [ ] SSH: `PasswordAuthentication no`, `PubkeyAuthentication yes`, root login disabled
- [ ] fail2ban installed with an active `sshd` jail
- [ ] Non-root sudo admin user created and tested with key login
- [ ] Evidence (commands and screenshots) in `docs/`

### Application

- [x] Passwords hashed with bcrypt (never stored in plain text)
- [x] Secret key read from the environment, not stored in source code
- [x] Debug mode off
- [x] Parameterized SQL queries (no string-built SQL)
- [x] Server-side authorization check on borrower records (403 on mismatch)
- [x] Session cookies: `HttpOnly`, `SameSite=Lax`, `Secure` on HTTPS
- [x] Security headers: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`
- [x] HTTPS enforced on the live site
- [x] Alerts page requires login and escapes attacker-supplied values (`textContent`)

> Tick the server items only after you have verified them on your VM.

---

## 6. Vulnerabilities found and fixed

### 6.1 Broken access control (IDOR) – OWASP A01

**Before:** any logged-in user could change the number in `/borrower/<id>` and read another borrower's record, including their national ID and loan balance.

**Fix:** the view compares the ID in the URL with `session["borrower_id"]`, which is set by the server at login and signed with `SECRET_KEY`. If they differ, the request is logged and the server returns **403**.

```python
if session.get("borrower_id") != borrower_id:
    abort(403)
```

The dashboard also lists only the user's own record. Full before/after evidence is in `docs/IDOR_report.md`.

### 6.2 SQL injection – OWASP A03

**Before:** `/search` built SQL by string concatenation, so the input `' OR '1'='1` returned every borrower.

**Fix:** parameterized query, where input is always treated as data and never as SQL:

```python
db.execute("SELECT * FROM borrowers WHERE name = ? LIMIT 50", (name,))
```

Suspicious input is also logged as an `sqli_attempt` event.

---

## 7. Detection and alerts

| Event | Trigger |
|---|---|
| `login_failed` | Wrong username or password |
| `idor_blocked` | A user requests another borrower's record |
| `sqli_attempt` | Search input contains SQL meta-characters or keywords |

- **Logs:** JSON lines in `<LOG_DIR>/app.log`
- **Alerts:** `<LOG_DIR>/alerts.json`, shown at `/alerts` (login required), auto-refreshing every 10 s
- **On the VM:** `microdetect.service` tails `app.log` and writes alerts

Managing the service on the VM:

```bash
sudo systemctl enable --now microdetect.service   # start now and at boot
sudo systemctl status microdetect.service
sudo systemctl stop microdetect.service
journalctl -u microdetect.service -f              # live service logs
```

---

## 8. Test checklist

| # | Test | Expected result | Result |
|---|---|---|---|
| 1 | Register with a valid national ID, then log in | Dashboard shows own record | ☐ |
| 2 | Open `/borrower/<own id>` | Page loads | ☐ |
| 3 | Open `/borrower/<other id>` | **403 Forbidden** | ☐ |
| 4 | `/search?name=<real name>` | One matching row | ☐ |
| 5 | `/search?name=' OR '1'='1` | No extra rows | ☐ |
| 6 | Wrong-password login | `login_failed` alert appears on `/alerts` within 10 s | ☐ |
| 7 | `pytest` | All tests pass | ☐ |
| 8 | Live site served over HTTPS | Padlock shown, HTTP redirects | ☐ |

Mark each box after testing, and add your `pytest` output or a screenshot in `docs/`.

---

## 9. Client handover note

**To:** GreenLeaf Microfinance Cooperative
**From:** Anas Zia, Cyber Security Intern

This project delivers a hardened demonstration of the GreenLeaf lending portal. The server was secured with a firewall, key-only SSH and fail2ban. Two common web vulnerabilities, broken access control (IDOR) and SQL injection, were identified, fixed and covered by automated tests. A log-based detection system raises alerts on failed logins, blocked access attempts and suspected injection, shown on a live dashboard.

**Limitations.** This is a demo, not a production certification. Data is fictional, the database is SQLite, and the free hosting tier has no background services or uptime guarantee.

**Before production, GreenLeaf should:**

1. Move to a production-grade database and managed hosting
2. Add rate limiting and account lockout on login
3. Add CSRF protection on all forms
4. Add multi-factor authentication and a password policy
5. Centralise logging and alerting, and encrypt sensitive fields such as national IDs
6. Patch the OS and dependencies regularly
7. Commission an independent penetration test

**Client sign-off**

I confirm I have received the deliverables described in this document.

Name: ______________________  Signature: ______________________  Date: ____________

---

## 10. Deliverables

- [x] Hardening guide and VM evidence (`docs/`)
- [x] Flask lending portal source code
- [x] IDOR and SQL injection reports, patched code and unit tests
- [x] Detection script, `microdetect.service` and alerts dashboard
- [x] Live deployment: https://manaszia.pythonanywhere.com
- [ ] Demo video: add link at the top of this file
- [x] This README

## 11. Licence and credits

Educational project completed during the Ezitech cyber security internship, based on industry case study CS-501. All data is fictional.

live link:

	https://manaszia.pythonanywhere.com
yt: https://www.youtube.com/watch?v=eLn7zoJ4O0M
