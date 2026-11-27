# SecureGate — CodeAlpha Task 3: Secure Coding Review

## Project overview
SecureGate is a small Python Flask login and registration application created for a secure coding review. It demonstrates password hashing, server-side validation, CSRF protection, login rate limiting, secure session settings, parameterized ORM queries and HTTP security headers.

## Requirements
- Python 3.10 or newer
- Internet connection for the first installation of Python packages

## Run on Windows
1. Extract this ZIP file.
2. Open the extracted folder in Command Prompt or VS Code.
3. Run: `py -m venv .venv`
4. Run: `.venv\Scripts\activate`
5. Run: `py -m pip install -r requirements.txt`
6. Set a strong local secret key for this terminal session:
   `set SECRET_KEY=replace-with-a-long-random-secret`
7. Run: `py app.py`
8. Open `http://127.0.0.1:5000` in your browser.

If `py` is not recognized, try `python` in place of `py`. If neither command works, install Python from python.org and enable "Add Python to PATH".

## Important
This is an educational local demonstration, not a production-ready identity service. Do not use real passwords or personal information. Before deployment, use HTTPS, set `COOKIE_SECURE=1`, store secrets in a proper secret manager, configure production database backups, logging and monitoring, and arrange independent security testing. The development fallback secret key must never be used in deployment.
