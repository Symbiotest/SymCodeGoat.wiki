# Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')

| Property |  |
|:-----------|-------|
| Language | go |
| Severity | ![high](https://img.shields.io/badge/High-important) |
| CWE | CWE-79: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') |
| OWASP | A07:2017 - Cross-Site Scripting (XSS) |
| Confidence Level | medium |
| Impact Level | medium |
| Likelihood Level | high |

## Description

User input is being directly inserted into manually built HTML strings without proper sanitization. This bypasses safe rendering methods and can let malicious code be injected into web pages.

## Impact

If exploited, attackers could execute JavaScript in users' browsers (XSS), potentially stealing sensitive data like session cookies, impersonating users, or defacing your site. This can lead to data breaches and loss of user trust.

