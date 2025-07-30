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

Slack App tokens have been found hard-coded in the source code. Storing sensitive credentials directly in code makes them easy to accidentally leak or expose, increasing the risk of unauthorized access.

## Impact

If attackers obtain these hard-coded tokens, they could access or control your Slack app, potentially stealing messages, sending unauthorized commands, or compromising sensitive data. This could lead to data breaches, loss of control over integrations, and reputational damage.

