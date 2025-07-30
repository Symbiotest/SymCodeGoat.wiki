# Inadequate Encryption Strength

| Property |  |
|:-----------|-------|
| Language | hcl |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-326: Inadequate Encryption Strength |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

The Data Fusion instance is not configured to enable Stackdriver Monitoring, which means important operational and security metrics are not being collected or monitored.

## Impact

Without Stackdriver Monitoring, issues such as performance bottlenecks, configuration errors, or potential security incidents may go undetected, making it harder to respond to problems or investigate suspicious activity. This could lead to prolonged outages or compromise of sensitive data.

