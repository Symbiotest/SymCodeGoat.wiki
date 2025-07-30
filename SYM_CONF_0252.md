# Omission of Security-relevant Information

| Property |  |
|:-----------|-------|
| Language | hcl |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-223: Omission of Security-relevant Information |
| OWASP | A09:2021 - Security Logging and Monitoring Failures |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

This code defines AWS security group rules without meaningful descriptions, or leaves the description empty or set to a default value. Missing or generic descriptions make it difficult to understand the purpose of each rule.

## Impact

Without clear descriptions, it becomes challenging to audit, troubleshoot, or manage security groups, increasing the risk of misconfigurations going unnoticed. This can lead to accidental exposure of resources or delayed response to security incidents.

