# Key Management Errors

| Property |  |
|:-----------|-------|
| Language | ![hcl](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-320: CWE CATEGORY: Key Management Errors](https://cwe.mitre.org/data/definitions/320.html) |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | Low |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

The AKS cluster is not configured to use a disk encryption set, meaning the data stored on managed disks is not encrypted with a customer-managed key. This leaves sensitive data at rest potentially unprotected.

## Impact

Without disk encryption, attackers or unauthorized users who gain access to the underlying storage could read sensitive information from disks. This increases the risk of data exposure and may violate compliance requirements for data protection.

