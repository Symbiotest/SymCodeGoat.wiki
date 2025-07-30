# Use of Hard-coded Credentials

| Property |  |
|:-----------|-------|
| Language | regex |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-798: Use of Hard-coded Credentials |
| OWASP | A07:2021 - Identification and Authentication Failures |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | low |

## Description

A Planetscale OAuth token has been found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally share or expose, increasing the risk of unauthorized access.

## Impact

If an attacker obtains this token, they could gain unauthorized access to your Planetscale database, potentially viewing, modifying, or deleting sensitive data. This could lead to data breaches, loss of service, and compromise of customer or business information.

