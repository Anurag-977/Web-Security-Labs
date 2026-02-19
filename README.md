#  Web Security Labs

Hands-on web application security testing labs including vulnerability analysis, exploitation, and remediation strategies.

---

##  Objective

This repository documents practical web security vulnerabilities discovered in intentionally vulnerable applications. The goal is to understand:

- How vulnerabilities occur
- How attackers exploit them
- How developers should fix them
- How security professionals document findings

All testing is performed in controlled lab environments for educational purposes.

---

##  Target Platform

- OWASP Juice Shop
- Local virtual lab setup using Kali Linux
- Burp Suite for traffic interception and analysis

---

#  Lab 1 – SQL Injection Authentication Bypass

---

##  Vulnerability Overview

The login functionality of the application is vulnerable to SQL Injection. This vulnerability allows attackers to bypass authentication and gain unauthorized administrative access.

---

##  Affected Endpoint

 - POST /rest/user/login

When admin@juice-sh.op'-- is injected into the email field:

The single quote (') closes the original string in the SQL query.

The -- operator starts a SQL comment.

Everything after --, including the password condition, is ignored.

As a result, the database validates only the username and skips password verification.

This allows authentication bypass.

---

##  Impact

Successful exploitation allows:

- Unauthorized login without valid credentials
- Administrative account takeover
- Exposure of sensitive application data
- Privilege escalation

This vulnerability compromises:

- Confidentiality
- Integrity
- Authentication mechanisms

---

##  Proof of Concept
---

### Payload Used

 - Email: admin@juice-sh.op'--
 - Password: anything



### Exploitation Result

The application authenticated the attacker as the administrator without verifying the password.

---

##  Root Cause

The backend application directly inserted user input into SQL queries without using parameterized queries or prepared statements. This allowed attackers to manipulate query logic.

---

##  Remediation Recommendations

### 1. Use Parameterized Queries
Prepared statements should be used to separate user input from SQL query logic.

### 2. Input Validation
Strict input validation must be implemented to block malicious characters.

### 3. Deploy Web Application Firewall (WAF)
A WAF can detect and block SQL Injection attempts.

### 4. Least Privilege Database Access
Database users should have minimal permissions required for application functionality.

---

##  Skills Demonstrated

- SQL Injection exploitation
- Authentication bypass analysis
- HTTP traffic analysis using Burp Suite
- Vulnerability reporting and remediation planning

---

## Disclaimer

This project is created strictly for educational and ethical security research purposes using intentionally vulnerable applications.

---

##  Personal Reflection

During this lab, I learned how small input validation mistakes in authentication logic can lead to complete system compromise. This exercise improved my understanding of backend trust boundaries and SQL query structure.

##  Future Labs (Planned)

- Cross-Site Scripting (XSS)
- Broken Authentication
- Insecure Direct Object Reference (IDOR)
- Cross-Site Request Forgery (CSRF)
- Session Management Vulnerabilities

---




