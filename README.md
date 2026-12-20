# Web Security Labs

Hi, I'm Anurag — a final-year BTech Cyber Security student in India. I'm
preparing for VAPT / junior penetration tester roles, and this repo is where
I keep the labs I actually do, with my own notes on what I tried, what
failed, and what finally worked.

Everything here is done on intentionally vulnerable lab apps (PortSwigger
Web Security Academy, OWASP Juice Shop). Nothing is tested on real systems.

## How I work on a lab

I don't start with a payload. My order is:

1. Put a unique marker (usually `test12345`) in the input.
2. Find where it comes back — page, Inspect, hidden elements. That's the
   context.
3. Test which special characters survive: are `< >`, quotes, backslashes
   encoded or not?
4. Let the context decide the payload.
5. Screenshot the proof, then redo the lab later without hints. I only
   count a lab as "done alone" after that blind redo.

## Labs

### [SQL Injection](labs/sql-injection/README.md)

| # | Lab | Target | Severity | Status |
|---|-----|--------|----------|--------|
| 01 | [Authentication bypass](labs/sql-injection/01-auth-bypass/README.md) | OWASP Juice Shop | Critical (CVSS 9.8) | Done, screenshots pending |

### [Cross-Site Scripting (XSS)](labs/xss/README.md)

| # | Lab | Context | Severity | Status |
|---|-----|---------|----------|--------|
| 01 | [Reflected XSS](labs/xss/01-reflected-html/README.md) | HTML text | Medium (6.1) | Blind redo done |
| 02 | [Stored XSS](labs/xss/02-stored-html/README.md) | HTML text, saved comment | High (7.2) | Blind redo done |
| 03 | [DOM XSS](labs/xss/03-dom-document-write/README.md) | `document.write` sink | Medium (6.1) | Blind redo done, badge note inside |
| 04 | [Attribute XSS](labs/xss/04-attribute/README.md) | `value="..."` attribute | Medium (6.1) | Blind redo done |
| 05 | [JavaScript string XSS](labs/xss/05-javascript-string/README.md) | `var searchTerms = '...'` | Medium (6.1) | Blind redo done |
| 06 | [Stored XSS in `href`](labs/xss/06-href/README.md) | Link URL / scheme | Medium (6.1) | Guided, blind redo pending |
| 07 | [JS string, quotes escaped](labs/xss/07-js-string-escaped-quote/README.md) | Escaped quote, open backslash | Medium (6.1) | Guided, blind redo pending |

My one-page comparison of the first five XSS contexts is in
[labs/xss/xss-contexts-map.md](labs/xss/xss-contexts-map.md), and the
blind-redo screenshots are in
[labs/xss/blind-redo-19dec/](labs/xss/blind-redo-19dec/).

## Planned next

These are not done yet — they move up only after I solve them and redo
them without hints.

- **Access control / IDOR** — two-account testing, horizontal and vertical
  privilege checks
- **File upload and LFI / path traversal** — upload validation and file
  access controls (this is a known gap for me)
- **Broken authentication** — password reset, OTP rate limiting, session
  handling
- **CSRF and session management** — state-changing requests, session
  lifecycle

## Repo structure

```text
.
├── README.md
├── labs/
│   ├── sql-injection/
│   │   └── 01-auth-bypass/
│   └── xss/
│       ├── 01-reflected-html/
│       ├── 02-stored-html/
│       ├── 03-dom-document-write/
│       ├── 04-attribute/
│       ├── 05-javascript-string/
│       ├── 06-href/
│       ├── 07-js-string-escaped-quote/
│       ├── blind-redo-19dec/
│       └── xss-contexts-map.md
└── templates/
    └── lab-report-template.md
```

Each lab folder has my write-up and the screenshots from my own session.
Tools I mostly use: Burp Suite, browser dev tools, and a Linux terminal.
