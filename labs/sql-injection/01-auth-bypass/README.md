# SQL Injection 01 — Authentication Bypass

| Field | Detail |
|---|---|
| Target | OWASP Juice Shop (intentionally vulnerable app) |
| Category | SQL injection, authentication bypass |
| Endpoint | `POST /rest/user/login` |
| Auth required | No |
| Severity | Critical — CVSS 9.8 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`) |
| CWE | CWE-89 |
| Status | Done, evidence screenshots pending |

## Summary

The login endpoint places the submitted email directly into an SQL
query. Injecting a quote followed by an SQL comment removes the
password condition from the query, allowing login as the admin user
without knowing the password.

## Steps to reproduce

1. Open the login page (or intercept the request in Burp Suite).
2. Submit the following credentials — the password value does not
   matter, as it is never checked:

   ```http
   POST /rest/user/login
   Content-Type: application/json

   {
     "email": "admin@juice-sh.op'--",
     "password": "anything"
   }
   ```

3. The application logs in as admin. The backend query is built
   roughly as "find user where email = '…' and password = '…'"; the
   injected `'` closes the email string early and `--` comments out
   the rest of the query, including the password condition, so only
   the admin email is checked.

## Proof of concept

Evidence screenshots are still to be added in `screenshots/`:

- [ ] Burp request with the injected email
- [ ] Response / logged-in admin session
- [ ] An admin-only page after the bypass

## Impact

Anyone who can reach the login page can take over the admin account
without credentials, gaining whatever the admin can see and change in
the application. The 9.8 score reflects this lab scenario; on a real
engagement it would be confirmed against actual exposure.

## Root cause

User input was concatenated into the SQL query as text, so input could
change the query's logic instead of being treated as data.

## Remediation

Use parameterized queries / prepared statements everywhere input
reaches the database; this is the fix, as it keeps code and data
separate. Supporting measures: least-privilege database account for
the application, server-side email format validation, generic login
errors, and logging of failed attempts. A WAF or input validation
alone is not a substitute. Verify by sending the same payload again:
login should fail with a generic error and `admin@juice-sh.op'--`
should be treated as a literal, nonexistent email.

## Notes

The root cause — input treated as code instead of data — is the same
pattern behind the XSS labs in this repo, in a database query instead
of a web page.
