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

Hard-coded Etsy access tokens have been detected in the source code. Storing credentials directly in code makes them easy to accidentally expose or leak, putting sensitive access at risk.

## Impact

If an attacker obtains these tokens—such as through a public code repository—they could access Etsy accounts or APIs with the same permissions as your application, potentially leading to data breaches, unauthorized transactions, or abuse of your services.

