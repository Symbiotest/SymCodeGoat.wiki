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

The IAM policy grants sensitive actions—such as creating access keys or login profiles—on other users or wildcard resources. This broad permission can let unauthorized users escalate their privileges in the AWS account.

## Impact

If exploited, an attacker could create credentials or change passwords for other users, gaining administrative access and potentially taking full control of your AWS environment. This could lead to data breaches, resource misuse, or service disruptions.

