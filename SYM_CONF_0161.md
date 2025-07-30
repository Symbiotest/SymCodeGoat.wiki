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

The storage bucket is configured to allow access to 'allAuthenticatedUsers', making it publicly accessible to anyone with a Google account. This means unauthorized users can view or modify the contents of the bucket.

## Impact

If exploited, attackers or unintended users could access sensitive files, upload malicious content, or disrupt storage resources. This can lead to data leaks, compliance violations, or service disruptions affecting your organization and customers.

