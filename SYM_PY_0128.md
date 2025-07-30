# Active Debug Code

| Property |  |
|:-----------|-------|
| Language | python |
| Severity | ![high](https://img.shields.io/badge/High-important) |
| CWE | CWE-489: Active Debug Code |
| OWASP | A06:2017 - Security Misconfiguration |
| Confidence Level | high |
| Impact Level | medium |
| Likelihood Level | high |

## Description

The Flask application is running with debug mode enabled ('debug=True'). This exposes sensitive error messages and internal application details that should not be visible in production environments.

## Impact

If exploited, attackers can access detailed debug information, including stack traces and environment variables, which may reveal secrets or allow code execution. This can lead to data breaches, compromise of the server, or further attacks against your application and infrastructure.

