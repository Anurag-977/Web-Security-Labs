# Lab XX — [Vulnerability Name]

## Summary

[One paragraph: what is vulnerable, who can exploit it, and what they gain.]

| Field | Detail |
|---|---|
| Target | [Lab application and version, if known] |
| Vulnerability class | [OWASP category] |
| Affected endpoint | `[METHOD] /path` |
| Authentication required | [No / low-privilege user / admin] |
| Severity | [Critical / High / Medium / Low] |
| CVSS v3.1 | [Score and vector, with a short justification] |
| CWE | [CWE-ID and name] |

## Affected endpoint

```http
[METHOD] /path
[Relevant headers]

[Request body, with secrets and tokens removed]
```

## Steps to reproduce

1. [Start from a clean state. Name the account/role used.]
2. [Exact navigation or request sent.]
3. [Exact payload or changed parameter.]
4. [What to observe to confirm the finding.]

## Proof of concept

- Payload / changed value: `[value]`
- Result: [what happened]

### Evidence

- [ ] Screenshot of the request in Burp Suite (secrets redacted)
- [ ] Screenshot of the response or resulting state
- [ ] Before/after comparison, where relevant

Never include real credentials, session tokens, cookies, or personal data.

## Impact

[Confidentiality, integrity, and availability impact. Who is affected and what an attacker gains. Avoid claiming impact that was not demonstrated.]

## Root cause

[Why the code or configuration allowed this. Name the missing or broken control.]

## Remediation

1. [Primary fix a developer can implement.]
2. [Supporting / defense-in-depth controls.]
3. [Logging, monitoring, or regression test to add.]

## Verification after fix

[Repeat the proof of concept and state the expected secure result.]

## Skills demonstrated

- [Skill 1]
- [Skill 2]

## Personal reflection

[What this lab taught me and what I would test next on a similar feature.]

## Disclaimer

This lab was performed in a controlled, intentionally vulnerable environment for educational purposes only.
