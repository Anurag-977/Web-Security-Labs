# Lab 02 — Reflected Cross-Site Scripting (XSS)

## Summary

The search feature reflects user input on the results page without output
encoding. Because the input lands in an HTML context, an attacker can inject
HTML and JavaScript that runs in a victim's browser under the site's origin
when the victim opens a crafted search link.

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy lab — "Reflected XSS into HTML context with nothing encoded" |
| Vulnerability class | Cross-Site Scripting (OWASP Top 10: Injection) |
| Affected endpoint | `GET /?search=` (search parameter) |
| Authentication required | No |
| Severity | Medium |
| CVSS v3.1 | 6.1 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` (network-reachable, no privileges, but victim interaction is required and impact is in the victim's browser context) |
| CWE | CWE-79 — Improper Neutralization of Input During Web Page Generation |

## Steps to reproduce

1. Open the lab and use the search box on the home page.
2. Search for a unique marker: `test12345`. Observe that the marker is
   reflected on the results page. This confirms reflection and shows the
   context: the input appears as page text, i.e. an HTML context.
3. Test whether special characters are encoded by searching:
   `test12345<b>HELLO</b>`. Observe that **HELLO** renders in bold,
   proving `<` and `>` are not encoded and the input is parsed as HTML.
4. Search for the proof-of-concept payload: `<script>alert(1)</script>`.
5. Observe the JavaScript alert box showing `1`, and the lab banner
   "Congratulations, you solved the lab".

## Proof of concept

- Payload: `<script>alert(1)</script>`
- Result: The injected script executed in the browser and displayed an
  alert, confirming reflected XSS. The alert is only proof of execution;
  the same channel can run arbitrary JavaScript in the victim's session.

### Evidence

- [x] Screenshot showing the payload in the URL, the alert box, and the
  lab's "Solved" status in a single frame:

![Reflected XSS alert and solved lab](screenshots/lab2-xss-alert-solved.png)

Never include real credentials, session tokens, cookies, or personal data.

## Impact

An attacker who gets a victim to open a crafted link can run JavaScript in
the victim's browser under the trusted site's origin: showing a fake login
form, redirecting the victim, or performing actions in the victim's
authenticated session.

## Root cause

User input is inserted into the HTML response without context-appropriate
output encoding, so the browser cannot distinguish attacker-supplied markup
from the page's own markup. Input is treated as code instead of data — the
same principle as SQL injection, applied to the HTML page instead of a
database query.

## Remediation

1. Apply context-appropriate output encoding before inserting user input
   into a page (encode `<`, `>`, `&`, quotes as HTML entities in HTML
   context), ideally through the framework's auto-escaping templates.
2. Add a Content-Security-Policy as defense-in-depth; it is a safety net,
   not a substitute for encoding.
3. Add regression tests that search for markup payloads and assert they
   render as inert text.

## Verification after fix

Repeat the proof of concept: searching `<script>alert(1)</script>` should
display the payload as plain text on the results page and no alert should
fire.

## Skills demonstrated

- Identifying reflection points with a unique marker before choosing a payload
- Determining the injection context (HTML) and testing character encoding
- Building a minimal proof of concept and capturing evidence

## Personal reflection

The key lesson: in XSS, do not start with a payload. First find where the
input comes back (the context), then test which characters survive, and let
the context decide the payload. Next I would test attribute and JavaScript
contexts, where the breakout characters differ.

## Disclaimer

This lab was performed in a controlled, intentionally vulnerable environment
for educational purposes only.
