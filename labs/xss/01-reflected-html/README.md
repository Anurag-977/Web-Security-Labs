# XSS 01 — Reflected XSS, HTML Context

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy — "Reflected XSS into HTML context with nothing encoded" |
| Category | Reflected XSS, HTML text context |
| Endpoint | `GET /?search=` |
| Auth required | No |
| Severity | Medium — CVSS 6.1 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`) |
| CWE | CWE-79 |
| Status | Solved guided, blind redo done |

## Summary

The search term is reflected into the results page HTML without any
output encoding. A crafted search link containing a `<script>` tag
executes JavaScript in the browser of anyone who opens it, under the
site's origin.

## Steps to reproduce

1. Search a unique marker, `test12345`. It appears as plain text on
   the results page, so the input lands in HTML text context.
2. Search `test12345<b>HELLO</b>`. HELLO renders bold, which confirms
   `<` and `>` are not encoded and the input is parsed as HTML.
3. Search `<script>alert(1)</script>`. The alert fires and the lab
   shows Solved.

## Proof of concept

![Payload in URL, alert, and LAB Solved in one frame](screenshots/lab2-xss-alert-solved.png)

## Impact

A victim who opens a crafted search link runs attacker JavaScript in
their browser under the site's origin. User interaction (opening the
link) is required, which is why this scores lower than the stored
variant in the next lab.

## Root cause

User input is inserted into the HTML response without output encoding,
so the browser cannot distinguish attacker markup from the page's own.
Input is treated as code instead of data.

## Remediation

Encode user input for the HTML context before rendering (`<`, `>`, `&`
and quotes become HTML entities), preferably through the framework's
auto-escaping templates. A Content-Security-Policy is a useful extra
layer, but encoding is the fix. Verify by searching
`<script>alert(1)</script>` again: it should display as plain text
with no alert.

## Notes

The method used here — marker first, find the context, test which
characters survive, then build the payload — is the same order I
followed in every XSS lab after this one.
