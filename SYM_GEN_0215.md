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

Sensitive Shopify custom access tokens have been found hard-coded in the source code. Storing credentials directly in code can expose them to anyone with access to the repository, increasing the risk of unauthorized access.

## Impact

If attackers obtain these tokens, they could gain unauthorized access to Shopify resources, potentially allowing data theft, account takeover, or manipulation of store operations. This can lead to data breaches, financial loss, and damage to customer trust.

