# Lab 07 — Stored XSS into an Anchor `href` Attribute

## Summary

The comment form's **Website** field is stored and later rendered as the
`href` value of the comment author's name:

```html
<a id="author" href="USER_INPUT">author-name</a>
```

Double quotes are HTML-encoded, so the attacker cannot break out of the
attribute and add an event handler. That protection is not enough: the
application does not validate the URL scheme. Supplying a `javascript:`
URL makes the browser execute JavaScript when a visitor clicks the
author name.

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy lab — "Stored XSS into anchor href attribute with double quotes HTML-encoded" |
| Vulnerability class | Stored Cross-Site Scripting, URL/`href` context |
| Affected feature | Blog comment Website field, rendered as the author link's `href` |
| Authentication required | No |
| User interaction | Victim must click the comment author's name |
| Severity | Medium |
| CVSS v3.1 | 6.1 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` |
| CWE | CWE-79 — Improper Neutralization of Input During Web Page Generation |

## Steps to reproduce

1. Open a blog post and submit a comment with a unique marker in the
   **Website** field, for example `test12345`.
2. Return to the blog post and inspect the comment author's name. The
   marker appears inside the link destination:

   ```html
   <a id="author" href="test12345">author-name</a>
   ```

   The context is therefore the complete URL value, not HTML text.
3. A Website value of only `alert(1)` does **not** execute. It produces:

   ```html
   <a id="author" href="alert(1)">author-name</a>
   ```

   Without a scheme, the browser treats `alert(1)` as a relative URL
   path and tries to navigate to it. It does not interpret the text as
   JavaScript.
4. Submit another comment with this Website value:

   ```text
   javascript:alert(1)
   ```

5. Click the comment author's name. The `javascript:` scheme tells the
   browser that the rest of the URL is JavaScript, so `alert(1)` runs in
   the page's origin and the lab is solved.

## Proof of concept

- Payload: `javascript:alert(1)` in the comment Website field
- Trigger: Clicking the stored comment author's name
- Result: JavaScript executed in the victim's browser under the site's
  origin, despite double quotes being HTML-encoded.

### Evidence

- [x] The unsuccessful `alert(1)`-only attempt, showing that it was
  stored as a plain relative `href` value rather than executable code:

![href containing only alert(1)](screenshots/href-xss-01-alert-only-attempt.png)

- [x] LAB Solved after using the `javascript:` URL:

![Stored href XSS lab solved](screenshots/href-xss-02-solved.png)

Never include real credentials, session tokens, cookies, or personal data.

## Impact

The payload is stored with the comment, so it remains available to later
visitors. A visitor who clicks the author's name runs attacker-controlled
JavaScript under the trusted site's origin. Depending on the page and the
victim's session, this can support actions such as presenting a fake login
form, redirecting the victim, or performing actions available to that
user. The alert is only proof of execution.

## Root cause

The application encoded double quotes but did not validate the URL
scheme. Encoding prevents attribute breakout; it does not make an
attacker-controlled URL safe. In a URL context, the scheme itself must
be controlled.

## Remediation

1. Parse the submitted value as a URL instead of inserting it directly.
2. Allow only expected schemes, normally `http:` and `https:`.
3. Reject `javascript:`, `data:`, `vbscript:`, and other unapproved
   schemes after normalizing whitespace and control characters.
4. Continue applying attribute encoding when rendering the validated URL.
5. Use a Content-Security-Policy as defense-in-depth, not as the primary
   fix.

## Verification after fix

Submit `javascript:alert(1)` in the Website field. The value should be
rejected, removed, or rendered as a harmless non-executable link, and
clicking the author's name should not execute JavaScript. A normal
`https://example.com` website link should still work if external links
are intended.

## Skills demonstrated

- Finding a stored input in an `href` context with a unique marker
- Distinguishing a relative URL from an executable `javascript:` URL
- Recognising that quote encoding does not replace URL-scheme validation
- Explaining why a click is required and scoring that interaction

## Personal reflection

The payload did not need to break out of the attribute because the whole
`href` value was attacker-controlled. `alert(1)` alone was only a path;
adding `javascript:` changed how the browser interpreted the same code.

## Disclaimer

This lab was performed in a controlled, intentionally vulnerable environment
for educational purposes only.
