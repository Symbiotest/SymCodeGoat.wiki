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

Slack legacy workspace tokens are hard-coded into the source code, exposing sensitive authentication credentials. Storing secrets directly in code makes them easy to leak and accessible to anyone with code access.

## Impact

If exposed, attackers can use the token to access Slack workspaces, read or send messages, retrieve sensitive data, or impersonate users. This can lead to data breaches, unauthorized access, and potential compromise of internal communications.

