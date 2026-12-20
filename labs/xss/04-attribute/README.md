# XSS 04 — Reflected XSS in an Attribute

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy — "Reflected XSS into attribute with angle brackets HTML-encoded" |
| Category | Reflected XSS, quoted attribute context |
| Endpoint | `GET /?search=`, reflected in the search input |
| Auth required | No |
| Severity | Medium — CVSS 6.1 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`) |
| CWE | CWE-79 |
| Status | Solved guided, blind redo done |

## Summary

The search term is reflected inside the search box's `value="..."`
attribute. Angle brackets are HTML-encoded, so injecting a new tag is
not possible — but the double quote is not encoded, so the attribute
can be closed and a new event-handler attribute added to the existing
tag.

## Steps to reproduce

1. Search a marker, `test12345`, and find it in Inspect:
   `<input type="text" name="search" value="test12345">`. The context
   is a quoted attribute value.
2. Test encoding: `<` and `>` are encoded, `"` is not.
3. Search `"onmouseover="alert(1)`. The generated tag becomes:

   ```html
   <input type="text" name="search" value onmouseover="alert(1)">
   ```

   The first `"` closes `value`, `onmouseover="alert(1)` adds the
   handler, and the page's own closing quote completes it.
4. Move the mouse over the search box. The alert fires on hover and
   the lab shows Solved; nothing executes on page load.

## Proof of concept

![Marker inside the value attribute](screenshots/attribute-xss-01-context.png)

![Alert and LAB Solved, injected onmouseover visible in Inspect](screenshots/attribute-xss-02-alert-solved.png)

## Impact

A victim who opens a crafted search link and moves the mouse over the
search box executes attacker JavaScript under the site's origin.

## Root cause

Encoding was applied for the wrong context: angle brackets were
encoded, but not the double quote that delimits this attribute.
Partial encoding is not protection.

## Remediation

Encode for the actual context — in a quoted attribute, quotes must be
encoded too — ideally through the framework's context-aware encoding.
Verify by searching `"onmouseover="alert(1)`: the input should stay
inside `value="..."` as inert text, with no `onmouseover` attribute
in the DOM and no alert on hover.

## Notes

In HTML text the payload is a tag; inside an attribute the payload is
a quote plus a new attribute. Which characters survive encoding
matters as much as finding the reflection.
