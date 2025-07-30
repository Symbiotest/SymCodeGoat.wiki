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

A Fastly API token has been found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally leak or expose, putting sensitive access at risk.

## Impact

If an attacker obtains this token, they could gain unauthorized access to your Fastly account, modify configurations, or disrupt services. This can lead to data breaches, service outages, or misuse of infrastructure resources.

