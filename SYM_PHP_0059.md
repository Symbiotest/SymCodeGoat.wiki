# Cross-Site Request Forgery (CSRF)

| Property |  |
|:-----------|-------|
| Language | php |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-352: Cross-Site Request Forgery (CSRF) |
| OWASP | A05:2021 - Security Misconfiguration |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | low |

## Description

Passing false or 0 as the third argument to this function will not cause the script to die, making the check useless.

