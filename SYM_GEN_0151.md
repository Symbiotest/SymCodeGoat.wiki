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

A hard-coded EasyPost API token was found in the codebase. Storing credentials directly in source code makes them easy to accidentally leak and exposes sensitive access to anyone with code access.

## Impact

If exposed, attackers could use the leaked EasyPost API token to access, modify, or abuse your shipping and logistics services, potentially resulting in unauthorized transactions, data breaches, or financial loss for your organization.

