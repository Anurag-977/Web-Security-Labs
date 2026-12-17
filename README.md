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

## Planned labs

These are planned, not yet completed. A lab moves to the table above only after I can reproduce it without hints and have added evidence.

| # | Lab | Focus |
|---|-----|-------|
| 02 | Cross-Site Scripting (XSS) | Reflected, stored, and DOM context identification |
| 03 | Broken Access Control / IDOR | Two-account testing, horizontal and vertical privilege checks |
| 04 | File Upload and Path Traversal / LFI | Upload validation, path handling, and file access controls |
| 05 | Broken Authentication | Password reset, OTP rate limiting, and session handling |
| 06 | CSRF and Session Management | State-changing requests and session lifecycle |

## Repository structure

```text
.
├── README.md
├── labs/
│   └── 01-sql-injection-auth-bypass/
│       ├── README.md
│       └── screenshots/
└── templates/
    └── lab-report-template.md
```

Each completed lab follows the same structure: summary, severity, affected endpoint, reproduction steps, proof of concept, impact, root cause, remediation, and evidence.

## Skills demonstrated

- Manual web application testing with Burp Suite
- SQL injection analysis and authentication bypass validation
- HTTP request/response analysis
- Vulnerability impact and root-cause analysis
- Remediation planning and security report writing

## Disclaimer

This project is created strictly for educational and ethical security research using intentionally vulnerable applications.
