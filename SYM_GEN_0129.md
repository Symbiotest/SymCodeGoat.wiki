# Use of Hard-coded Credentials

| Property |  |
|:-----------|-------|
| Language | regex |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-798: Use of Hard-coded Credentials](https://cwe.mitre.org/data/definitions/798.html) |
| OWASP | A07:2021 - Identification and Authentication Failures |
| Confidence Level | Low |
| Impact Level | Medium |
| Likelihood Level | Low |

## Description

Sensitive Authress service client access keys have been found hard-coded in the source code. Storing credentials directly in code makes them easy to discover and misuse by anyone with code access.

## Impact

If exposed, attackers could use these keys to gain unauthorized access to protected services or data, potentially leading to data breaches, privilege escalation, or service abuse. This can compromise the security of your application and put sensitive information at risk.

