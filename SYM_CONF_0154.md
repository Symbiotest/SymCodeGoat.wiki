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

The code assigns IAM roles at the project level to Google Cloud's default Compute Engine service account. Using default service accounts can grant excessive permissions and increase the risk of unintended access.

## Impact

If exploited, attackers or unauthorized users could leverage the default service account to access or modify resources across the project, potentially leading to data exposure, privilege escalation, or disruption of cloud services.

