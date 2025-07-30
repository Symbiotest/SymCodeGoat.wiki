# Improper Access Control

| Property |  |
|:-----------|-------|
| Language | ![hcl](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-284: Improper Access Control](https://cwe.mitre.org/data/definitions/284.html) |
| OWASP | A05:2017 - Broken Access Control |
| Confidence Level | Low |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

The Azure File Sync resource is configured to allow public network access, meaning it can be reached from any internet location. This lacks proper access controls and exposes your storage to unauthorized users.

## Impact

If exploited, attackers could access, modify, or delete files stored in Azure File Sync from outside your trusted network. This could lead to data breaches, data loss, or compliance violations.

