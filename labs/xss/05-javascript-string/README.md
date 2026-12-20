# XSS 05 — Reflected XSS in a JavaScript String

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy — "Reflected XSS into a JavaScript string with angle brackets HTML encoded" |
| Category | Reflected XSS, JavaScript string context |
| Endpoint | `GET /?search=`, reflected in a script block |
| Auth required | No |
| Severity | Medium — CVSS 6.1 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`) |
| CWE | CWE-79 |
| Status | Solved guided, blind redo done |

## Summary

The search term is reflected inside a single-quoted JavaScript string,
`var searchTerms = 'USER_INPUT';`. Angle brackets are HTML-encoded,
but the single quote is not escaped, so the string can be closed and
arbitrary JavaScript expression code injected.

## Steps to reproduce

1. Search a marker and find it in Inspect:
   `var searchTerms = 'test1234';`. The context is a JavaScript
   string, not HTML.
2. I first tried `'alert(1)'`. It did not execute: the generated code
   `var searchTerms = ''alert(1)'';` is invalid JavaScript because
   the pieces are not joined by an operator.
3. Search `'-alert(1)-'`. The generated code is
   `var searchTerms = ''-alert(1)-'';` — the first `'` closes the
   string, `-` joins it to `alert(1)`, and the alert fires while the
   expression is evaluated. After dismissing the alert, the lab shows
   Solved.

## Proof of concept

![Marker inside the JavaScript string](screenshots/js-string-xss-01-context.png)

![Alert firing with ''-alert(1)-'' in Inspect](screenshots/js-string-xss-02-alert.png)

## Impact

A victim who opens a crafted search link executes attacker JavaScript
under the site's origin, with no further interaction.

## Root cause

Encoding did not match the context: angle brackets were encoded while
quotes were left open inside a JavaScript string.

## Remediation

Do not build JavaScript strings by interpolating user input. Pass data
through JSON encoding with correct escaping, or use `textContent` /
DOM APIs instead of inline script interpolation. Verify by searching
`'-alert(1)-'`: it should remain inert text inside the string and no
alert should fire.

## Notes

`'+alert(1)+'` also works: the operator only keeps the expression
valid, and `alert(1)` runs during evaluation either way (result `NaN`
with `-`, the string `"undefined"` with `+`). In this context the
payload is a quote plus a valid expression, not a tag.
