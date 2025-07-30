# Incorrect Default Permissions

| Property |  |
|:-----------|-------|
| Language | ruby |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-276: Incorrect Default Permissions |
| OWASP | A01:2021 - Broken Access Control |
| Confidence Level | medium |
| Impact Level | medium |
| Likelihood Level | medium |

## Description

The code uses user-supplied input (like query parameters or cookies) to access session data. This allows attackers to control which session keys are used, potentially exposing or manipulating sensitive session information.

## Impact

If exploited, an attacker could read or overwrite session values, leading to unauthorized access, privilege escalation, or bypassing security checks like authentication and CSRF protection. This can compromise user accounts and the overall security of the application.

