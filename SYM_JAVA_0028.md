# Improper Authentication

| Property |  |
|:-----------|-------|
| Language | kotlin |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-287: Improper Authentication |
| OWASP | A02:2017 - Broken Authentication |
| Confidence Level | medium |
| Impact Level | medium |
| Likelihood Level | low |

## Description

The code allows anonymous binding to an LDAP server, meaning users can connect without providing any authentication. This makes it possible for anyone to query or interact with your LDAP directory without verifying their identity.

## Impact

If exploited, attackers could gain unauthorized access to sensitive directory information, potentially exposing user accounts, organizational structure, or other confidential data. This can lead to data leaks, privilege escalation, or make it easier for attackers to move laterally within your systems.

