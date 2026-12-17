# Lab 01 — SQL Injection Authentication Bypass

## Summary

The login functionality of OWASP Juice Shop is vulnerable to SQL injection. By injecting SQL syntax into the email field, an unauthenticated attacker can bypass password verification and authenticate as the administrator.

| Field | Detail |
|---|---|
| Target | OWASP Juice Shop (intentionally vulnerable lab application) |
| Vulnerability class | SQL Injection / Broken Authentication |
| Affected endpoint | `POST /rest/user/login` |
| Authentication required | No |
| Severity | Critical |
| CVSS v3.1 | 9.8 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CWE | CWE-89: Improper Neutralization of Special Elements used in an SQL Command |

> Severity note: the CVSS score reflects unauthenticated remote authentication bypass with full account takeover in this lab context. In a real engagement, scoring is confirmed against the actual deployment, exposed data, and compensating controls.

## Affected endpoint

```http
POST /rest/user/login
Content-Type: application/json

{
  "email": "admin@juice-sh.op'--",
  "password": "anything"
}
```

## How the payload works

When `admin@juice-sh.op'--` is injected into the email field:

1. The single quote (`'`) closes the original string in the SQL query.
2. The `--` operator starts a SQL comment.
3. Everything after `--`, including the password condition, is ignored.
4. The database validates only the username and skips password verification.

This allows authentication bypass without knowing the administrator's password.

## Steps to reproduce

1. Open the OWASP Juice Shop lab application.
2. Go to the login page.
3. Intercept the login request in Burp Suite, or submit the form directly.
4. Enter the following values:
   - Email: `admin@juice-sh.op'--`
   - Password: `anything`
5. Submit the request to `POST /rest/user/login`.
6. Observe that the application authenticates the session as the administrator without verifying the password.

## Proof of concept

- Payload used in the email field: `admin@juice-sh.op'--`
- Password supplied: any value
- Result: authenticated as administrator

### Evidence to attach

Add redacted screenshots to the `screenshots/` folder and link them here:

- [ ] Login request in Burp Suite showing the injected email value
- [ ] Successful response / authenticated administrator session
- [ ] Administrator-only page or account view after bypass

Do not include real credentials, tokens, cookies, or personal data in screenshots.

## Impact

Successful exploitation allows:

- unauthorized login without valid credentials,
- administrative account takeover,
- exposure of sensitive application data,
- privilege escalation and further application compromise.

This compromises confidentiality, integrity, and the authentication mechanism itself.

## Root cause

The backend inserted user input directly into an SQL query without parameterized queries or prepared statements. This allowed attacker-controlled input to change the logic of the query instead of being treated as data.

## Remediation

### 1. Use parameterized queries (primary fix)

Use prepared statements / parameterized queries everywhere user input reaches the database. This separates SQL code from user-supplied data and prevents input from changing query logic.

### 2. Apply least-privilege database access

The application database account should have only the permissions it needs. It should not have administrative database rights.

### 3. Add supporting controls

- Validate input format on the server side (for example, a valid email format) as defense in depth. Input validation alone is not a substitute for parameterized queries.
- Return generic authentication errors and log failed login attempts.
- A WAF may detect and block some injection attempts, but it is a supporting control only and must not be relied on as the fix.
- Add regression tests that attempt SQL injection payloads against authentication and search endpoints.

## Verification after fix

After remediation, repeat the proof of concept. The expected result is a failed login with a generic error, and the payload must be treated as a literal email value rather than SQL syntax.

## Skills demonstrated

- SQL injection exploitation and analysis
- Authentication bypass validation
- HTTP traffic analysis using Burp Suite
- Impact, root-cause, and remediation reporting

## Personal reflection

During this lab, I learned how a small input-handling mistake in authentication logic can lead to complete system compromise. This exercise improved my understanding of backend trust boundaries and SQL query structure.

## Disclaimer

This lab was performed in a controlled, intentionally vulnerable environment for educational purposes only.
