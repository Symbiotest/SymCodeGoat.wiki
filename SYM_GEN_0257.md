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

Sensitive Contentful Delivery API tokens have been found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally expose and puts confidential access at risk.

## Impact

If these tokens are leaked, attackers could gain unauthorized access to your Contentful data, potentially reading, modifying, or deleting content. This can lead to data breaches, loss of control over your content, and reputational or regulatory consequences.

