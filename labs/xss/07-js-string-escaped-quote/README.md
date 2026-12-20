# XSS 07 — JS String with Single Quotes Escaped

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy — "Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped" |
| Category | Reflected XSS, JavaScript string context with escaping |
| Endpoint | `GET /?search=`, reflected in a script block |
| Auth required | No |
| Severity | Medium — CVSS 6.1 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`) |
| CWE | CWE-79 |
| Status | Solved guided, blind redo pending |

## Summary

The search term is reflected inside `var searchTerms = 'USER_INPUT';`,
and single quotes are escaped with a backslash. However, backslashes
supplied by the attacker are not escaped, so an attacker backslash
pairs with the site's escape backslash and frees the quote to close
the string.

## Steps to reproduce

1. Search the payload from the previous JS-string lab,
   `'-alert(1)-'`. It does not execute: the generated code is
   `var searchTerms = '\'-alert(1)-\'';`, so both quotes are escaped
   and the payload stays text inside the string.
2. Search `\'-alert(1)//`. The site inserts its own escape backslash
   before the quote, producing:

   ```javascript
   var searchTerms = '\\'-alert(1)//';
   ```

   Here `\\` is one literal backslash inside the string, so the
   following `'` is unescaped and closes the string; `-` joins the
   expression, `alert(1)` runs, and `//` comments out the rest of the
   line. The alert fires and the lab shows Solved.

## Proof of concept

![Old payload escaped and inert](screenshots/js-escaped-01-old-payload-escaped.png)

![Intermediate attempt: backslash freed the quote, expression still invalid](screenshots/js-escaped-02-close-guess.png)

![Alert and LAB Solved, generated code visible in Inspect](screenshots/js-escaped-03-alert-solved.png)

## Impact

A victim who opens a crafted search link executes attacker JavaScript
under the site's origin, despite the site's quote escaping.

## Root cause

Escaping was incomplete and order-sensitive: quotes were escaped but
existing backslashes were not escaped first, so the attacker could
neutralize the site's own escape character.

## Remediation

Do not interpolate user input into JavaScript strings; pass data
through a proper JSON serializer. If manual escaping is unavoidable,
escape backslashes before quotes. Verify by searching
`\'-alert(1)//`: it should stay inert data inside the string, and
normal searches containing apostrophes or backslashes should still
display correctly.

## Notes

`\'` is a quote as text inside the string; `\\'` is a literal
backslash inside the string followed by a quote that closes it.
Reading the generated code character by character shows exactly where
the string ends and execution begins.
