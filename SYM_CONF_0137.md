# Improper Privilege Management

| Property |  |
|:-----------|-------|
| Language | ![hcl](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-269: Improper Privilege Management](https://cwe.mitre.org/data/definitions/269.html) |
| OWASP | A04:2021 - Insecure Design |
| Confidence Level | Low |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

The IAM policy grants full administrative access ('Action' and 'Resource' set to '*'), allowing any action on any AWS resource. This violates the principle of least privilege and exposes the account to excessive risk.

## Impact

If exploited, an attacker or compromised user could take complete control of all AWS resources, including deleting data, modifying configurations, or escalating privileges, potentially resulting in total compromise of the cloud environment.

