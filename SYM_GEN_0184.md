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

A GoCardless API token was found hard-coded in the source code. Storing sensitive credentials directly in code can expose them if the code is shared or leaked.

## Impact

If an attacker gains access to the exposed API token, they could perform unauthorized actions on your GoCardless account, such as initiating or modifying payments, leading to financial loss or data breaches.

