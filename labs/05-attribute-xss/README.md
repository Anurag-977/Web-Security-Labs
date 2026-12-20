# Lab 05 — Reflected XSS into an Attribute (Angle Brackets Encoded)

## Summary

The search term is reflected inside the `value` attribute of the search
input. Angle brackets are HTML-encoded, so injecting a new tag such as
`<script>` does not work. However, double quotes are not encoded, so an
attacker can close the `value` attribute and inject a new event-handler
attribute into the existing `<input>` tag.

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy lab — "Reflected XSS into attribute with angle brackets HTML-encoded" |
| Vulnerability class | Reflected Cross-Site Scripting, attribute context |
| Affected endpoint | `GET /?search=` reflected in `<input ... value="...">` |
| Authentication required | No |
| Severity | Medium |
| CVSS v3.1 | 6.1 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` |
| CWE | CWE-79 — Improper Neutralization of Input During Web Page Generation |

## Steps to reproduce

1. Search for a unique marker: `test12345`.
2. Inspect the page and search the DOM for the marker. It is reflected as:
   `<input type="text" placeholder="Search the blog..." name="search" value="test12345">`
   The context is a **quoted attribute value**, not HTML text.
3. Note that `<` and `>` are encoded, so a new tag cannot be injected.
   The double quote is not encoded, so the attribute can be closed.
4. Search for: `"onmouseover="alert(1)`
   - The first `"` closes the `value` attribute.
   - `onmouseover="alert(1)` adds a new event-handler attribute.
   - The page's own closing `"` completes the injected attribute.
   The resulting tag is:
   `<input ... name="search" value onmouseover="alert(1)">`
5. Move the mouse over the search box. The `onmouseover` handler fires
   and the alert appears; the lab shows as solved.

## Proof of concept

- Payload: `"onmouseover="alert(1)` in the `search` parameter
- Result: An event handler was injected into the existing input element
  and executed JavaScript on mouse-over, without injecting any new tag.

### Evidence

- [x] Marker reflected inside the `value` attribute:

![Marker in value attribute](screenshots/attribute-xss-01-context.png)

- [x] Alert firing with LAB Solved, and the injected
  `onmouseover="alert(1)"` attribute visible in the Inspector:

![Attribute XSS alert and solved lab](screenshots/attribute-xss-02-alert-solved.png)

Never include real credentials, session tokens, cookies, or personal data.

## Impact

A victim opening a crafted link and moving the mouse over the search box
runs attacker JavaScript under the site's origin. Other event attributes
can reduce the interaction needed. The key point is that encoding only
angle brackets is not sufficient protection in an attribute context.

## Root cause

Output encoding was incomplete for the context: `<` and `>` were encoded,
but the double quote that delimits the attribute value was not. Encoding
must match the exact context — in a quoted attribute, quotes must be
encoded as well.

## Remediation

1. Encode all characters that are special in the context, including
   quotes in attribute values, ideally via auto-escaping templates.
2. Prefer frameworks that encode by context automatically.
3. Add a Content-Security-Policy as defense-in-depth.

## Verification after fix

Search for `"onmouseover="alert(1)`: the whole payload should remain
inside the `value` attribute as inert text, no `onmouseover` attribute
should appear in the DOM, and hovering should not fire an alert.

## Skills demonstrated

- Identifying an attribute context with a marker and dev tools
- Recognising partial encoding (angle brackets encoded, quotes not)
- Injecting an event-handler attribute instead of a new tag

## Personal reflection

Context decides everything. In HTML text, the payload is a tag; inside a
quoted attribute with encoded angle brackets, the payload is a quote plus
a new attribute. Checking which characters survive encoding is as
important as finding the reflection.

## Disclaimer

This lab was performed in a controlled, intentionally vulnerable environment
for educational purposes only.
