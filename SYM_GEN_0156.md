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

A DigitalOcean access token has been found hard-coded in the source code. Storing secrets like API tokens directly in code exposes them to anyone with repository access and increases the risk of accidental leaks.

## Impact

If an attacker obtains this access token, they could gain unauthorized access to your DigitalOcean account, potentially leading to resource manipulation, data exposure, service disruption, or unexpected costs for your organization.

