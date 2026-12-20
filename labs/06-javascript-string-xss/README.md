# Lab 06 — Reflected XSS into a JavaScript String

## Summary

The search term is reflected inside a JavaScript string:
`var searchTerms = '...';`. Angle brackets are HTML-encoded, so a new
tag cannot be injected. However, the single quote is not escaped, so an
attacker can close the string and inject JavaScript into the existing
expression.

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy lab — "Reflected XSS into a JavaScript string with angle brackets HTML encoded" |
| Vulnerability class | Reflected Cross-Site Scripting, JavaScript string context |
| Affected endpoint | `GET /?search=` reflected in `var searchTerms = '...';` |
| Authentication required | No |
| Severity | Medium |
| CVSS v3.1 | 6.1 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` |
| CWE | CWE-79 — Improper Neutralization of Input During Web Page Generation |

## Steps to reproduce

1. Search for a unique marker, for example `test1234`.
2. Inspect the page and search the DOM for the marker. It appears as:
   `var searchTerms = 'test1234';`
   The context is a **single-quoted JavaScript string**, not HTML text
   or an attribute value.
3. The single quote is not escaped, so the string can be closed.
   A first guess, `'alert(1)'`, is not enough: it produces
   `''alert(1)''`, which is invalid JavaScript because the pieces are
   not joined by an operator.
4. Search for: `'-alert(1)-'`
   - The first `'` closes the string.
   - `-` joins the empty string to `alert(1)` as one expression.
   - The second `-` joins `alert(1)` to the reopened string.
   - The final `'` reopens a string so the page's own `';` completes
     valid code: `var searchTerms = ''-alert(1)-'';`
5. The alert fires while the expression is evaluated.

`'+alert(1)+'` also works. The operator's job is only to keep the
expression syntactically valid; `alert(1)` runs while JavaScript
evaluates the expression either way. With `-` the result is `NaN`;
with `+` the result is the string `"undefined"`, because `alert`
returns `undefined`. The resulting value of `searchTerms` does not
matter for the exploit.

## Proof of concept

- Payload: `'-alert(1)-'` in the `search` parameter
- Equivalent variant: `'+alert(1)+'`
- Result: The string was closed and arbitrary JavaScript executed,
  without injecting any new tag.

### Evidence

- [x] Marker reflected inside the JavaScript string:

![Marker in JavaScript string](screenshots/js-string-xss-01-context.png)

- [x] Alert firing, with `''-alert(1)-''` visible in the Inspector.
  The badge in this frame still reads Not solved because the alert
  had not been dismissed yet; after dismissing it, LAB Solved showed:

![JavaScript string XSS alert](screenshots/js-string-xss-02-alert.png)

Never include real credentials, session tokens, cookies, or personal data.

## Impact

A victim opening a crafted link runs attacker JavaScript under the
site's origin. Encoding angle brackets does not protect a JavaScript
string context if quotes are left unescaped.

## Root cause

Output encoding did not match the context. In a JavaScript string,
quotes and backslashes must be escaped, or the value must be passed
through a safe serializer such as JSON encoding. HTML-encoding angle
brackets alone is not sufficient.

## Remediation

1. Do not build JavaScript strings by concatenating user input.
2. Pass data to JavaScript through JSON encoding with proper escaping.
3. Prefer `textContent` and DOM APIs over inline script interpolation.
4. Add a Content-Security-Policy as defense-in-depth.

## Verification after fix

Search for `'-alert(1)-'`: the payload should remain inside the string
as inert text, for example `var searchTerms = '\'-alert(1)-\'';`, and
no alert should fire.

## Skills demonstrated

- Identifying a JavaScript string context with a marker and dev tools
- Building a payload from the context: close string, operator,
  function call, operator, reopen string
- Recognising that several operators work because only syntactic
  validity matters

## Personal reflection

In this context the payload is not a tag or an attribute; it is a
quote plus an expression. The first guess failed only because the
pieces were not joined. Checking that the final code is valid
JavaScript is part of building the payload.

## Disclaimer

This lab was performed in a controlled, intentionally vulnerable environment
for educational purposes only.
