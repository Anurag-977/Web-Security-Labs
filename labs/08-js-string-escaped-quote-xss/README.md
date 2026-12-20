# Lab 08 — Reflected XSS in a JavaScript String with Single Quotes Escaped

## Summary

The search term is reflected inside a single-quoted JavaScript string:

```javascript
var searchTerms = 'USER_INPUT';
```

Angle brackets and double quotes are HTML-encoded. Single quotes are
backslash-escaped, so the earlier payload `'-alert(1)-'` becomes inert
text inside the string. However, backslashes supplied by the attacker
are not escaped. By placing a backslash immediately before a single
quote, the attacker makes the application's escape backslash pair with
their own backslash. The quote is then free to close the string.

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy lab — "Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped" |
| Vulnerability class | Reflected Cross-Site Scripting, JavaScript string context with incomplete escaping |
| Affected endpoint | `GET /?search=` reflected in `var searchTerms = '...';` |
| Authentication required | No |
| Severity | Medium |
| CVSS v3.1 | 6.1 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` |
| CWE | CWE-79 — Improper Neutralization of Input During Web Page Generation |

## Steps to reproduce

1. Search for a marker and inspect the page. The input appears inside:

   ```javascript
   var searchTerms = 'test12345';
   ```

2. Try the payload from the earlier JavaScript-string lab:

   ```text
   '-alert(1)-'
   ```

   It does not execute. The application escapes both single quotes:

   ```javascript
   var searchTerms = '\'-alert(1)-\'';
   ```

   Here `\'` means "a quote character inside the string", so the whole
   payload remains text.

3. Notice the weakness: the application adds a backslash before a quote,
   but it does not escape a backslash already supplied by the attacker.

4. Search for:

   ```text
   \'-alert(1)//
   ```

5. The application sees the single quote and inserts its own escape
   backslash before it. The generated code becomes:

   ```javascript
   var searchTerms = '\\'-alert(1)//';
   ```

6. JavaScript reads that code as follows:
   - The first `'` starts the string.
   - `\\` is an escaped backslash, meaning one literal `\` inside the
     string.
   - The next `'` is no longer escaped, so it closes the string.
   - `-` joins the string to the next expression.
   - `alert(1)` executes.
   - `//` comments out the rest of the line, including the page's
     original closing quote and following code.

7. The alert fires and the lab shows **LAB Solved**.

## Why the payload works

The attacker supplied this sequence:

```text
\'-alert(1)//
```

The application transformed only the quote:

```text
\\'-alert(1)//
```

That extra backslash was intended to neutralize the quote. Instead, it
paired with the attacker's backslash to form `\\`, which JavaScript
treats as one literal backslash inside the string. Once that pair is
consumed, the quote becomes a real string delimiter again.

In short, escaping quotes without first escaping backslashes lets an
attacker neutralize the escape character itself.

## Proof of concept

- Payload: `\'-alert(1)//` in the `search` parameter
- Generated code: `var searchTerms = '\\'-alert(1)//';`
- Result: The string was closed and `alert(1)` executed, despite angle
  brackets and double quotes being HTML-encoded and single quotes being
  escaped.

### Evidence

- [x] The earlier payload `'-alert(1)-'` remained inside the string
  because both quotes were escaped:

![Old payload escaped](screenshots/js-escaped-01-old-payload-escaped.png)

- [x] A close attempt showed that supplying a backslash could free the
  quote, but the expression still needed correct operator placement:

![Close backslash attempt](screenshots/js-escaped-02-close-guess.png)

- [x] Alert firing with LAB Solved and the generated code visible in
  the Inspector:

![Escaped-quote XSS alert and solved](screenshots/js-escaped-03-alert-solved.png)

Never include real credentials, session tokens, cookies, or personal data.

## Impact

A victim opening a crafted link runs attacker-controlled JavaScript
under the site's origin. The alert is only proof of execution; the same
position could be used to present a fake login form, redirect the
victim, or perform actions available in the victim's browser session.

## Root cause

The escaping was incomplete and order-sensitive. The application escaped
single quotes but did not escape existing backslashes first. An attacker
could therefore turn the application's escape sequence into a literal
backslash and recover a working string delimiter.

## Remediation

1. Do not build JavaScript strings by concatenating user input.
2. Pass data through a safe JSON serializer with context-appropriate
   escaping.
3. If manual escaping is unavoidable, escape backslashes before quotes
   and handle line terminators and other JavaScript string delimiters.
4. Prefer `textContent` and DOM APIs over inline script interpolation.
5. Add a Content-Security-Policy as defense-in-depth.

## Verification after fix

Search for `\'-alert(1)//`. The complete payload should remain inert
data inside the string or be safely serialized, and no alert should
fire. Normal searches containing apostrophes and backslashes should
still display correctly.

## Skills demonstrated

- Identifying a JavaScript string context with browser developer tools
- Testing how quotes and backslashes are transformed
- Recognising incomplete escape logic
- Building a valid expression with an operator and line comment
- Explaining the difference between `\'` and `\\'`

## Personal reflection

The important detail was not merely adding a backslash. The supplied
backslash changed what the application's own escape backslash meant.
Reading the generated code character by character showed exactly where
the string ended and execution began.

## Disclaimer

This lab was performed in a controlled, intentionally vulnerable environment
for educational purposes only.
