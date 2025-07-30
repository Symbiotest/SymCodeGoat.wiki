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

A Coinbase access token was found hard-coded in the source code. Storing sensitive credentials like API keys directly in code makes them vulnerable to accidental exposure and unauthorized access.

## Impact

If an attacker obtains this access token, they could access or manipulate your Coinbase account and its assets, potentially leading to financial loss, data breaches, or unauthorized transactions. Leaked tokens can also be abused if the code is shared publicly or within the organization.

