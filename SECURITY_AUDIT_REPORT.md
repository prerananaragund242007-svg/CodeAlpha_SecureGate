p# Secure Coding Review Report
## CodeAlpha Cyber Security Internship — Task 3

**Project:** SecureGate Login and Registration Website  
**Technology:** Python, Flask, SQLite, HTML, CSS  
**Review type:** Source-code review and secure implementation review  
**Purpose:** Educational demonstration

## 1. Scope
The review covers account registration, sign-in, sign-out, password storage, user input handling, session configuration, database access and HTTP response headers.

## 2. Security issues considered and remediation

| Security risk | Why it matters | Secure coding measure in this project |
|---|---|---|
| Plain-text password storage | A database leak could expose users' original passwords. | Uses Werkzeug `generate_password_hash` and `check_password_hash`. |
| SQL injection | Unsafe SQL string concatenation can allow user input to change a database query. | Uses SQLAlchemy ORM query methods with bound parameters. |
| Cross-site request forgery (CSRF) | A malicious site may attempt to submit an unwanted request using a signed-in browser session. | Enables Flask-WTF CSRF protection and includes tokens in forms. |
| Brute-force login attempts | Repeated password guesses can target accounts. | Applies a request rate limit to login and registration POST requests. |
| Weak input validation | Unexpected values can cause errors or inconsistent account data. | Validates username format, email format and password length on the server. |
| Session misuse | Poor session settings can increase the impact of session theft. | Clears the session at login, sets a limited lifetime, and enables HttpOnly and SameSite cookie attributes. Secure cookies can be enabled for HTTPS deployment. |
| Clickjacking and unsafe content handling | Other sites may frame the app, and browsers may interpret content unexpectedly. | Adds `X-Frame-Options`, `X-Content-Type-Options`, a Content Security Policy and a Referrer Policy. |
| Account enumeration | Different login messages can reveal whether a username exists. | Uses the same generic error message for invalid username or password. |

## 3. Static analysis and manual review
Recommended review steps:
1. Install the dependencies from `requirements.txt`.
2. Run `python -m compileall .` to check Python syntax.
3. Run `python -m pip install bandit`.
4. Run `bandit -r . -x .venv` to perform a basic Python security scan.
5. Review each finding manually; automated tools can produce false positives and do not prove that an application is secure.
6. Test registration, valid login, invalid login, logout, invalid form input and rate-limit behavior using test accounts only.

## 4. Findings and limitations
This is a small demonstration application. The controls above reduce common risks but do not establish that the application is vulnerability-free. A full review should also examine dependency versions, deployment configuration, HTTPS, secret management, database permissions, logging, account recovery, email verification, multi-factor authentication and operational monitoring.

The fallback secret key in `app.py` is for local demonstration only. A unique secret must be supplied through the `SECRET_KEY` environment variable before deployment. Set `COOKIE_SECURE=1` only when the app is served over HTTPS.

## 5. Conclusion
The review demonstrates how common web-application risks can be addressed through secure coding practices. The project includes password hashing, server-side validation, CSRF protection, rate limiting, safer database queries, safer session settings and security response headers.

**Prepared for:** CodeAlpha Cyber Security Internship — Task 3: Secure Coding Review.
