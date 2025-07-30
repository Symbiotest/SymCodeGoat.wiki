# Key Management Errors

| Property |  |
|:-----------|-------|
| Language | hcl |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-320: CWE CATEGORY: Key Management Errors |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | low |

## Description

The AWS Backup vault resource is missing server-side encryption with a KMS key. This means backups stored in the vault are not protected at rest, leaving sensitive data unencrypted.

## Impact

If an attacker gains access to the unencrypted backup vault, they could read or steal sensitive backup data. This exposes confidential information, increases the risk of data breaches, and may violate compliance requirements.

