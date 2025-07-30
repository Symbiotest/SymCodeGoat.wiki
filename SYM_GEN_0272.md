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

Sensitive Sendinblue API tokens were found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally expose through version control or code sharing.

## Impact

If these API tokens are leaked, attackers could gain unauthorized access to your Sendinblue account, allowing them to send emails, access contact lists, or abuse your email infrastructure. This could lead to data breaches, spam, or reputational and financial damage.

