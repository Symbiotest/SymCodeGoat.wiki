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

DigitalOcean Personal Access Tokens (PATs) have been found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally expose and is not a secure practice.

## Impact

If attackers gain access to these hard-coded tokens, they could use them to access, modify, or delete resources in your DigitalOcean account. This could lead to data breaches, service disruptions, unauthorized infrastructure changes, and potential financial loss.

