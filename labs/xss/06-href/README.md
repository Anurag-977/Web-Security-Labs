# XSS 06 — Stored XSS in an Anchor `href`

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy — "Stored XSS into anchor href attribute with double quotes HTML-encoded" |
| Category | Stored XSS, URL/`href` context |
| Affected feature | Blog comment Website field, rendered as the author link's `href` |
| Auth required | No |
| User interaction | Victim must click the comment author's name |
| Severity | Medium — CVSS 6.1 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`) |
| CWE | CWE-79 |
| Status | Solved guided, blind redo pending |

## Summary

The comment form's Website field is stored and rendered as the `href`
of the comment author's name: `<a id="author" href="USER_INPUT">`.
Double quotes are HTML-encoded, so the attribute cannot be broken out
of — but the URL scheme is not validated. A `javascript:` URL executes
in the page's origin when a visitor clicks the author name.

## Steps to reproduce

1. Post a comment with Website set to a marker, `test12345`. Inspect
   the comment author's name: the marker is inside the `href`, so the
   full URL value is attacker-controlled.
2. I first tried Website = `alert(1)`. It was stored as
   `href="alert(1)"` and did not execute — without a scheme, the
   browser treats it as a relative URL path, not code.
3. Post a comment with Website = `javascript:alert(1)`.
4. Click the comment author's name. The alert fires and the lab shows
   Solved.

## Proof of concept

![alert(1) alone stored as a plain relative href — did not execute](screenshots/href-xss-01-alert-only-attempt.png)

![LAB Solved after using javascript:alert(1)](screenshots/href-xss-02-solved.png)

## Impact

The payload is stored with the comment, so it stays available to later
visitors. Anyone who clicks the author's name runs attacker JavaScript
under the site's origin; a click is required, which is reflected in
the CVSS score.

## Root cause

Quote encoding prevents attribute breakout, but it does not make an
attacker-controlled URL safe. In a URL context, the scheme itself must
be controlled, and it was not checked.

## Remediation

Parse the submitted value as a URL and allow only expected schemes
(normally `http:` and `https:`). Reject `javascript:`, `data:` and
other unapproved schemes after normalizing whitespace and control
characters, and keep attribute-encoding the validated URL when
rendering. Verify by submitting `javascript:alert(1)` as Website: it
should be rejected or rendered harmless, while a normal
`https://example.com` link still works.

## Notes

The scheme decides how the browser reads the `href`: `https:` opens a
website, `mailto:` opens email, `javascript:` runs code. Same
`alert(1)` text — adding the scheme changed it from an address into
execution.
