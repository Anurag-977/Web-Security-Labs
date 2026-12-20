# Web Security Labs

I'm Anurag, a final-year BTech Cyber Security student in India
preparing for VAPT / junior penetration tester roles. This repository
contains write-ups of the web security labs I have completed, with
reproduction steps, evidence screenshots, root cause, and remediation
for each.

All testing is done on intentionally vulnerable lab applications
(PortSwigger Web Security Academy, OWASP Juice Shop). No production
systems are tested.

## Method

For each lab I follow the same order: submit a unique marker
(`test12345`), find where it lands (page, Inspect, hidden elements) to
identify the context, test which special characters survive encoding,
and let the context decide the payload. A lab counts as done alone
only after I redo it later without hints (blind redo).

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

A one-page comparison of the first five XSS contexts is in
[labs/xss/xss-contexts-map.md](labs/xss/xss-contexts-map.md); blind-redo
screenshots are in [labs/xss/blind-redo-19dec/](labs/xss/blind-redo-19dec/).

## Planned

Not yet completed; a category is added only after its labs are solved
and redone without hints.

- **Access control / IDOR** — two-account testing, horizontal and
  vertical privilege checks
- **File upload and LFI / path traversal** — upload validation and
  file access controls
- **Broken authentication** — password reset, OTP rate limiting,
  session handling
- **CSRF and session management** — state-changing requests, session
  lifecycle

## Repository structure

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

Tools used: Burp Suite, browser developer tools, Linux terminal.
