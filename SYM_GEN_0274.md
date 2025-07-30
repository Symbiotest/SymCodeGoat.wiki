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

A LaunchDarkly access token was found hard-coded in the source code. Storing credentials directly in code exposes them to anyone with code access, increasing the risk of unauthorized use.

## Impact

If this token is leaked, attackers could gain access to your LaunchDarkly account, potentially changing feature flags, accessing sensitive project data, or disrupting application behavior. This can lead to security breaches, data loss, or service disruptions.

