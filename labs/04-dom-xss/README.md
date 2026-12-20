# Lab 04 — DOM-Based Cross-Site Scripting (XSS)

## Summary

The search tracking functionality reads the search term from the URL
(`location.search`, an attacker-controlled **source**) and writes it into
the page with `document.write` (a dangerous **sink**), inside the `src`
attribute of a hidden tracker image. Breaking out of that attribute lets
an attacker inject arbitrary HTML and JavaScript that runs in the victim's
browser. The server never reflects the payload; the whole flow happens in
client-side JavaScript.

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy lab — "DOM XSS in document.write sink using source location.search" |
| Vulnerability class | DOM-Based Cross-Site Scripting |
| Source | `location.search` (`search` query parameter) |
| Sink | `document.write` writing an `<img>` tracker tag |
| Authentication required | No |
| Severity | Medium |
| CVSS v3.1 | 6.1 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` (victim must open a crafted link; impact is in the victim's browser context) |
| CWE | CWE-79 — Improper Neutralization of Input During Web Page Generation |

## Steps to reproduce

1. Search for a unique marker: `test12345`.
2. Open the browser Inspector (right-click → Inspect) and search the DOM
   for `test12345`. It appears in two places: the results heading, and a
   hidden tracker image written by JavaScript:
   `<img src="/resources/images/tracker.gif?searchTerms=test12345">`.
   The second location is the sink, and the context is an **attribute
   value inside double quotes** — different from the HTML-text context of
   reflected/stored XSS, so the payload must first break out.
3. Search for the breakout payload: `"><svg onload=alert(1)>`
   - `"` closes the `src` attribute
   - `>` closes the `img` tag
   - `<svg onload=alert(1)>` injects a new element whose load event runs
     JavaScript
4. The alert fires, and the Inspector shows the injected
   `<svg onload="alert(1)">` element in the DOM.

## Proof of concept

- Payload: `"><svg onload=alert(1)>` in the `search` parameter
- Result: The injected SVG element executed `alert(1)` in the page,
  confirming DOM XSS via the `document.write` sink.

### Evidence

- [x] Marker located inside the tracker image `src` attribute in the DOM:

![Marker in img src attribute](screenshots/dom-xss-01-context.png)

- [x] Alert firing, with the injected `<svg onload="alert(1)">` visible in
  the Inspector:

![DOM XSS alert and injected svg element](screenshots/dom-xss-02-alert.png)

Never include real credentials, session tokens, cookies, or personal data.

## Impact

A victim opening a crafted link runs attacker JavaScript under the site's
origin: fake login forms, redirection, or actions in the victim's
authenticated session. DOM XSS can also evade server-side filtering and
logging, because the payload may never reach the server in a form the
server inspects.

## Root cause

Client-side JavaScript passes attacker-controllable data from a source
(`location.search`) to a sink that parses it as HTML (`document.write`)
without encoding or validation. Data is treated as markup instead of text.

## Remediation

1. Do not write untrusted data into the DOM with `document.write` or
   `innerHTML`. Build elements with safe DOM APIs and assign values via
   `textContent` or `setAttribute`, which treat data as text.
2. If HTML insertion is unavoidable, validate against a strict allowlist
   and encode for the exact context (attribute, HTML, JavaScript, URL).
3. Add a Content-Security-Policy as defense-in-depth.

## Verification after fix

Search for `"><svg onload=alert(1)>`: the term should be treated as inert
text, no `svg` element should appear in the DOM, and no alert should fire.

## Skills demonstrated

- Finding DOM XSS by tracing source → sink (`location.search` → `document.write`)
- Using browser dev tools to locate a marker and identify the exact context
- Crafting an attribute-breakout payload instead of reusing an HTML-context payload

## Personal reflection

The testing method stayed the same — marker first, context second, payload
last — but the context changed everything: inside a quoted attribute, the
payload must break out before it can inject. DOM XSS also taught me that
the vulnerable code can live entirely in the browser, so inspecting
client-side JavaScript is part of web testing, not an extra.

## Disclaimer

This lab was performed in a controlled, intentionally vulnerable environment
for educational purposes only.
