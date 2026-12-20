# Lab 03 — Stored Cross-Site Scripting (XSS)

## Summary

The blog comment functionality stores user input and later renders it on the
post page without output encoding. An attacker can store JavaScript in a
comment that executes in the browser of every visitor who views the post,
with no crafted link or victim interaction beyond opening the page.

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy lab — "Stored XSS into HTML context with nothing encoded" |
| Vulnerability class | Cross-Site Scripting (OWASP Top 10: Injection) |
| Affected endpoint | `POST /post/comment` (comment parameter), rendered on `GET /post?postId=` |
| Authentication required | No |
| Severity | High |
| CVSS v3.1 | 7.2 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` (stored payload executes for every viewer; no victim interaction beyond viewing the post) |
| CWE | CWE-79 — Improper Neutralization of Input During Web Page Generation |

## Steps to reproduce

1. Open any blog post and post a comment containing a unique marker:
   `test12345` (any name, a dummy email, website left blank).
2. Return to the post and confirm the marker comment is displayed. This
   proves the input is stored and rendered back in an HTML context.
3. Post a second comment: `test12345<b>HELLO</b>`. Observe that **HELLO**
   renders in bold, proving `<` and `>` are not encoded.
4. Post a third comment with the proof of concept:
   `<script>alert(1)</script>`.
5. View the post. The JavaScript alert fires and the lab shows
   "Congratulations, you solved the lab". Reloading the page fires the
   alert again, because the payload persists in storage.

## Proof of concept

- Payload: `<script>alert(1)</script>` submitted as a blog comment
- Result: The script executed on viewing the post and on every reload,
  confirming stored XSS. Unlike reflected XSS, no victim needs to click a
  crafted link; anyone viewing the post is affected.

### Evidence

- [x] Alert firing when the post is viewed:

![Stored XSS alert](screenshots/stored-xss-01-alert.png)

- [x] Lab solved banner:

![Lab solved](screenshots/stored-xss-02-solved.png)

- [x] The three test comments on the post — the marker, the bold HELLO
  encoding test, and the (invisible, executed) script comment:

![Comments showing marker and bold HELLO](screenshots/stored-xss-03-comments.png)

Never include real credentials, session tokens, cookies, or personal data.

## Impact

Every visitor to the post runs attacker-controlled JavaScript under the
site's origin, including authenticated users and administrators. This can
lead to session hijacking, actions performed as the victim, credential
phishing with fake forms, and defacement. Stored XSS is typically more
severe than reflected XSS because delivery needs no social engineering.

## Root cause

Stored user input is embedded into HTML responses without
context-appropriate output encoding. The application treats stored data as
trusted markup instead of untrusted data, so the browser executes it as
code. Encoding must be applied on output, including for data read back
from storage, not only for current request parameters.

## Remediation

1. Apply context-appropriate output encoding wherever stored input is
   rendered (HTML-encode `<`, `>`, `&`, quotes in HTML context), ideally
   via auto-escaping templates.
2. Validate input on arrival against the expected format as a supporting
   control; do not rely on blocklists or sanitization alone.
3. Add a Content-Security-Policy as defense-in-depth, and clean any
   already-stored malicious content.

## Verification after fix

Post `<script>alert(1)</script>` as a comment and view the post: the
payload should appear as inert plain text and no alert should fire, on
first view or reload.

## Skills demonstrated

- Testing stored input points (comments) with a marker, then an encoding probe
- Distinguishing stored from reflected XSS by persistence across reloads
- Capturing end-to-end evidence: payload effect, solved state, stored comments

## Personal reflection

Same root cause as reflected XSS, very different blast radius: persistence
turns one comment into an attack on every future visitor. The testing
method did not change — marker, encoding test, payload — only the delivery
did. Next I would test other contexts (attribute, JavaScript, DOM) where
the breakout characters differ.

## Disclaimer

This lab was performed in a controlled, intentionally vulnerable environment
for educational purposes only.
