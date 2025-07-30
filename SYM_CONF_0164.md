# Key Management Errors

| Property |  |
|:-----------|-------|
| Language | hcl |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-320: CWE CATEGORY: Key Management Errors |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

The Vertex AI Metadata Store resource is not configured to use a customer-managed encryption key (CMK) for its data. This means sensitive metadata may be encrypted only with default Google-managed keys, reducing control over data security.

## Impact

Without a CMK, your organization cannot control or revoke encryption keys, making it harder to manage access to sensitive information. If Google's default keys are compromised or subpoenaed, attackers or unauthorized parties could potentially access confidential metadata stored in Vertex AI.

