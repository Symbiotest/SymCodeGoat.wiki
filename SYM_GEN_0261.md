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

A SendGrid API token was found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally share or expose, increasing the risk of unauthorized access.

## Impact

If this token is leaked, attackers could use it to send emails or access sensitive functionality on behalf of your organization, potentially leading to spam, phishing, data leaks, or service abuse. This could result in reputational damage, account compromise, or unexpected costs.

