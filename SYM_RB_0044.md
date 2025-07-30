# Cross-Site Request Forgery (CSRF)

| Property |  |
|:-----------|-------|
| Language | ruby |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-352: Cross-Site Request Forgery (CSRF) |
| OWASP | A01:2021 - Broken Access Control |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

Disabling CSRF protection with 'skip_forgery_protection' removes safeguards against unauthorized form submissions from malicious websites. This makes it easier for attackers to trick users into performing unwanted actions while logged in.

## Impact

If exploited, attackers could force users to perform actions like changing account details or making transactions without their consent. This can lead to account compromise, data loss, or unauthorized access, potentially harming users and the organization.

