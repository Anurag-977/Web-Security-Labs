# XSS 02 — Stored XSS, HTML Context

| Field | Detail |
|---|---|
| Target | PortSwigger Web Security Academy — "Stored XSS into HTML context with nothing encoded" |
| Category | Stored XSS, HTML text context |
| Endpoint | `POST /post/comment`, rendered on `GET /post?postId=` |
| Auth required | No |
| Severity | High — CVSS 7.2 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N`) |
| CWE | CWE-79 |
| Status | Solved guided, blind redo done |

## Summary

Blog comments are stored and later rendered into the post page without
output encoding. A comment containing a `<script>` tag executes for
every visitor who opens the post, with no crafted link needed.

## Steps to reproduce

1. Post a comment containing a marker, `test12345`. It appears on the
   post, confirming comments are stored and rendered as HTML text.
2. Post `test12345<b>HELLO</b>`. HELLO renders bold, confirming `<`
   and `>` are not encoded.
3. Post `<script>alert(1)</script>`. The alert fires, the lab shows
   Solved, and refreshing the page fires it again because the payload
   is stored. In the comments list this comment appears empty — the
   script executed instead of displaying as text.

## Proof of concept

![Alert firing when the post is viewed](screenshots/stored-xss-01-alert.png)

![Lab solved banner](screenshots/stored-xss-02-solved.png)

![Test comments: marker, bold HELLO, and the script comment appearing empty](screenshots/stored-xss-03-comments.png)

## Impact

Unlike reflected XSS, no victim interaction with a crafted link is
needed: the attacker posts once and every future visitor, including
logged-in users, executes the script by opening the post. That
persistence is why this scores 7.2 instead of 6.1.

## Root cause

Stored comment data is printed into the page without encoding; data
read back from storage was treated as trusted markup.

## Remediation

Encode on output, ideally with auto-escaping templates — including
for data read back from storage, not only the current request.
Already-stored malicious comments also need to be cleaned up. Verify
by posting `<script>alert(1)</script>` again: it should appear as
plain text on first view and after refresh.

## Notes

The testing method was identical to the reflected lab. Only the
delivery changed — stored instead of reflected — and that changed the
severity.
