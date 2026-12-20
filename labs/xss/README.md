# XSS Labs

Seven PortSwigger Web Security Academy labs covering one vulnerability
class in seven different contexts: HTML text, stored comment, DOM
sink, attribute, JavaScript string, link `href`, and escaped quotes.
The context determines the payload shape in each case.

| # | Lab | Context | Key point | Status |
|---|-----|---------|-----------|--------|
| 01 | [Reflected, HTML context](01-reflected-html/README.md) | HTML text | Marker first, then check if `< >` survive | Blind redo done |
| 02 | [Stored, HTML context](02-stored-html/README.md) | Saved comment | Stored payload executes for every visitor | Blind redo done |
| 03 | [DOM, `document.write` sink](03-dom-document-write/README.md) | Tracker `img` attribute | Source-to-sink flow in the browser; check hidden elements | Blind redo done (badge stayed Not solved, note inside) |
| 04 | [Attribute context](04-attribute/README.md) | `value="..."` attribute | `< >` encoded but `"` open allows a new attribute | Blind redo done |
| 05 | [JavaScript string](05-javascript-string/README.md) | `var searchTerms = '...'` | Close the string, join with an operator | Blind redo done |
| 06 | [Anchor `href`](06-href/README.md) | Link URL | Quote encoding does not stop a `javascript:` URL | Guided, blind redo pending |
| 07 | [JS string, quotes escaped](07-js-string-escaped-quote/README.md) | Escaped quote | Backslashes not escaped, so the escape can be neutralized | Guided, blind redo pending |

Also in this folder:

- [xss-contexts-map.md](xss-contexts-map.md) — one-page comparison of
  the first five contexts.
- [blind-redo-19dec/](blind-redo-19dec/) — screenshots from redoing
  labs 01–05 without hints on 19 Dec 2026.
