# XSS 03 — DOM XSS, `document.write` Sink

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy — "DOM XSS in document.write sink using source location.search" |
| Category | DOM XSS, attribute context inside a `document.write` sink |
| Source | `location.search` (the `search` parameter) |
| Sink | `document.write` building a tracker `<img>` tag |
| Auth required | No |
| Severity | Medium — CVSS 6.1 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`) |
| CWE | CWE-79 |
| Status | Execution proven guided and in blind redo; badge note below |

## Summary

The server does not reflect the search term. The page's own JavaScript
reads it from `location.search` and writes it into a tracker image tag
with `document.write`, inside the `src` attribute. Breaking out of
that attribute injects a new element that executes JavaScript in the
victim's browser.

## Steps to reproduce

1. Search a marker, `test12345`, then search the DOM in Inspect. The
   marker appears in two places: the results heading
   (`0 search results for 'test12345'`) and a hidden tracker image,
   `<img src="/resources/images/tracker.gif?searchTerms=test12345">`.
2. The heading is plain text; the tracker image is the exploitable
   context, because the input sits inside a quoted attribute value
   written by `document.write`.
3. Search `"><svg onload=alert(1)>`. The `"` closes the `src`
   attribute, `>` closes the `img` tag, and the injected `svg`
   element fires the alert on load. `"><script>alert(1)</script>`
   also fired the alert.

## Proof of concept

![Marker inside the tracker img src in Inspect](screenshots/dom-xss-01-context.png)

![Alert firing, injected svg element visible in Inspect](screenshots/dom-xss-02-alert.png)

## Impact

A victim opening a crafted search link executes attacker JavaScript
under the site's origin. Because the vulnerable flow is entirely
client-side, server-side filtering or logging may not see the payload.

## Root cause

Client-side JavaScript passes attacker-controlled data from a source
(`location.search`) into a sink that parses it as HTML
(`document.write`) without encoding.

## Remediation

Do not write untrusted data into the DOM with `document.write` or
`innerHTML`. Build elements with DOM APIs and assign values through
`textContent` or `setAttribute`, which treat data as text. Verify by
searching `"><svg onload=alert(1)>`: no `svg` element should appear
in the DOM and no alert should fire.

## Notes

The alert fired and the injected element was visible in Inspect in
both the guided solve and the blind redo, but the PortSwigger badge
stayed "Not solved" after refresh and on the lab page. Execution is
proven; the platform badge is not claimed. The hidden tracker element,
not the visible heading, was the exploitable context — checking hidden
elements in Inspect is part of the method.
