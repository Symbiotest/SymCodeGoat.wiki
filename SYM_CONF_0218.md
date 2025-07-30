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

The Kubernetes Engine cluster is configured with logging disabled by setting 'logging_service = "none"'. This prevents collection of cluster activity logs that are important for monitoring and troubleshooting.

## Impact

Without logging enabled, security incidents, misconfigurations, or unauthorized actions may go undetected. This lack of visibility can hinder incident response, make audits difficult, and increase the risk of undetected breaches or data loss.

