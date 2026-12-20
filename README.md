# Web Security Labs

Hands-on web application security testing labs: vulnerability analysis, exploitation in controlled environments, evidence-based reporting, and remediation.

> All testing in this repository is performed only on intentionally vulnerable applications and lab environments created for education. No production system is tested without written authorization and a defined scope.

## Objective

This portfolio documents practical web security work and shows how I:

- identify and validate vulnerabilities manually,
- explain root cause and business impact,
- capture reproducible proof of concept evidence,
- recommend fixes a developer can implement,
- write findings in a client-style VAPT report format.

## Tools and platforms

- OWASP Juice Shop and other intentionally vulnerable lab applications
- Burp Suite for traffic interception, Repeater, and manual testing
- Browser developer tools
- Linux terminal

## Completed labs

| # | Lab | Vulnerability class | Target | Severity | Status |
|---|-----|---------------------|--------|----------|--------|
| 01 | [SQL Injection Authentication Bypass](labs/01-sql-injection-auth-bypass/README.md) | Injection / Broken Authentication | OWASP Juice Shop | Critical | Completed |
| 02 | [Reflected XSS — HTML Context](labs/02-cross-site-scripting/README.md) | Cross-Site Scripting (CWE-79) | PortSwigger Web Security Academy | Medium | Completed, blind redo done |
| 03 | [Stored XSS — HTML Context](labs/03-stored-xss/README.md) | Cross-Site Scripting (CWE-79) | PortSwigger Web Security Academy | Medium | Completed, blind redo done |
| 04 | [DOM XSS — document.write Sink](labs/04-dom-xss/README.md) | DOM Cross-Site Scripting (CWE-79) | PortSwigger Web Security Academy | Medium | Completed, blind redo done |
| 05 | [Reflected XSS — Attribute Context](labs/05-attribute-xss/README.md) | Cross-Site Scripting (CWE-79) | PortSwigger Web Security Academy | Medium | Completed, blind redo done |
| 06 | [Reflected XSS — JavaScript String Context](labs/06-javascript-string-xss/README.md) | Cross-Site Scripting (CWE-79) | PortSwigger Web Security Academy | Medium | Completed, blind redo done |
| 07 | [Stored XSS — Anchor `href` Context](labs/07-href-xss/README.md) | Cross-Site Scripting (CWE-79) | PortSwigger Web Security Academy | Medium | Completed guided, blind redo pending |
| 08 | [Reflected XSS — JavaScript String, Single Quotes Escaped](labs/08-js-string-escaped-quote-xss/README.md) | Cross-Site Scripting (CWE-79) | PortSwigger Web Security Academy | Medium | Completed guided, blind redo pending |

A one-page comparison of the first five XSS contexts is in
[labs/xss-five-labs-map.md](labs/xss-five-labs-map.md).

## Planned labs

These are planned, not yet completed. A lab moves to the table above only after I can reproduce it without hints and have added evidence.

| # | Lab | Focus |
|---|-----|-------|
| 09 | Broken Access Control / IDOR | Two-account testing, horizontal and vertical privilege checks |
| 10 | File Upload and Path Traversal / LFI | Upload validation, path handling, and file access controls |
| 11 | Broken Authentication | Password reset, OTP rate limiting, and session handling |
| 12 | CSRF and Session Management | State-changing requests and session lifecycle |

## Repository structure

```text
.
├── README.md
├── labs/
│   ├── 01-sql-injection-auth-bypass/
│   ├── 02-cross-site-scripting/
│   ├── 03-stored-xss/
│   ├── 04-dom-xss/
│   ├── 05-attribute-xss/
│   ├── 06-javascript-string-xss/
│   ├── 07-href-xss/
│   ├── 08-js-string-escaped-quote-xss/
│   └── xss-five-labs-map.md
└── templates/
    └── lab-report-template.md
```

Each completed lab follows the same structure: summary, severity, affected endpoint, reproduction steps, proof of concept, impact, root cause, remediation, and evidence.

## Skills demonstrated

- Manual web application testing with Burp Suite
- SQL injection analysis and authentication bypass validation
- XSS context identification: HTML text, stored, DOM source-to-sink, attribute, JavaScript string, anchor `href` URL-scheme, and escaped-quote/backslash contexts
- HTTP request/response analysis
- Vulnerability impact and root-cause analysis
- Remediation planning and security report writing

## Disclaimer

This project is created strictly for educational and ethical security research using intentionally vulnerable applications.
