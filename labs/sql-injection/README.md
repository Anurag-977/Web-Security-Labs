# SQL Injection Labs

Only one lab here so far, but it's the one that made the whole
"input treated as code" idea click for me — the same root cause I later
kept seeing in XSS, just in a database query instead of a web page.

| # | Lab | What it taught me | Status |
|---|-----|-------------------|--------|
| 01 | [Authentication bypass](01-auth-bypass/README.md) | A quote and `--` can comment out the password check | Done, evidence screenshots still pending |

More SQLi labs (UNION-based, blind) are on my list after I finish the
access-control and file-upload/LFI categories.
