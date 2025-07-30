# Improper Authentication

| Property |  |
|:-----------|-------|
| Language | javascript |
| Severity | ![high](https://img.shields.io/badge/High-important) |
| CWE | CWE-287: Improper Authentication |
| OWASP | A05:2021 - Security Misconfiguration |
| Confidence Level | high |
| Impact Level | high |
| Likelihood Level | medium |

## Description

The code decodes a JWT token without verifying its signature, which means it accepts any token as valid regardless of who created it. This allows untrusted or tampered tokens to be used in your application.

## Impact

If exploited, an attacker could forge JWT tokens with arbitrary claims to impersonate users, escalate privileges, or access protected resources. This can lead to unauthorized access, data breaches, and loss of application integrity.

