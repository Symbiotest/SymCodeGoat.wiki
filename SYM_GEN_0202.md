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

Sensitive Sentry access tokens have been found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally expose or leak, which is an insecure practice.

## Impact

If attackers gain access to these hard-coded tokens, they can potentially access your Sentry account, view sensitive error data, or manipulate project settings. This could lead to data breaches, loss of control over monitoring systems, and further compromise of your application's security.

