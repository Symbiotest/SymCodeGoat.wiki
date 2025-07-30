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

A Discord API token has been found hard-coded in the source code. Storing credentials directly in code exposes them to anyone with access to the repository, including accidental leaks through version control.

## Impact

If attackers obtain the Discord API token, they could gain unauthorized access to your Discord bot or user account, send malicious messages, steal sensitive data, or impersonate your service, potentially leading to data breaches or abuse of your Discord resources.

