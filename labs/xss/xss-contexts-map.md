# XSS Contexts Map — First Five Labs

Comparison of the first five XSS labs, written after redoing them
without hints (19 Dec 2026). The root cause was the same in each case
— user input treated as code/markup instead of data — but the context
the input landed in decided the payload shape.

| # | Lab | Where the input landed | Vulnerability | Payload shape |
|---|-----|------------------------|---------------|---------------|
| 01 | [Reflected](01-reflected-html/README.md) | `search` parameter, results page HTML text | Input inserted into HTML with no encoding | New tag: `<script>alert(1)</script>` |
| 02 | [Stored](02-stored-html/README.md) | Blog comment, saved and shown to every visitor | Comment stored and rendered without encoding | `<script>alert(1)</script>` in a comment |
| 03 | [DOM](03-dom-document-write/README.md) | URL `search` parameter, into client-side JavaScript | `location.search` (source) passed to `document.write` (sink); input inside a tracker `img` `src` attribute | Break out, then new element: `"><svg onload=alert(1)>` |
| 04 | [Attribute](04-attribute/README.md) | Search box `value="..."` attribute | `< >` encoded, double quote `"` not encoded | Close value, add event attribute: `"onmouseover="alert(1)` |
| 05 | [JavaScript string](05-javascript-string/README.md) | Inside `var searchTerms = '...';` | `< >` encoded, single quote `'` not escaped | Close string, join expression: `'-alert(1)-'` |

## Key differences

1. **Reflected:** the victim must open a crafted link.
2. **Stored:** the payload is saved, so every visitor is affected
   without any link — higher severity.
3. **DOM:** the vulnerable flow is in the browser's JavaScript
   (source to sink), not the server response. The alert fired and the
   injected element was visible in Inspect, but the PortSwigger badge
   stayed Not solved, including in the blind redo.
4. **Attribute:** even with tags blocked, an unencoded quote allows
   injecting a new attribute.
5. **JavaScript string:** a quote breaks out of the string; an
   operator keeps the resulting expression valid.

## Common root cause and fix

- Root cause: encoding did not match the context. HTML text, attribute
  values, and JavaScript strings each require different encoding.
- Fix: correct encoding/escaping per context, auto-escaping templates,
  safe DOM APIs such as `textContent`, and a Content-Security-Policy
  as an additional layer rather than the main fix.
- Method used in each lab: marker, find context, test encoding,
  payload, blind redo later.

Two further contexts were completed after this map:
[anchor `href`](06-href/README.md) (URL scheme not validated) and
[escaped quotes](07-js-string-escaped-quote/README.md) (backslashes
not escaped). Both are guided solves; blind redo pending.
