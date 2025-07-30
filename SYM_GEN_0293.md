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

A HubSpot API key has been found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally expose in version control or shared repositories.

## Impact

If this API key is leaked, attackers could gain unauthorized access to your HubSpot account, potentially viewing, modifying, or deleting sensitive marketing and customer data. This could lead to data breaches, account compromise, and reputational damage.

