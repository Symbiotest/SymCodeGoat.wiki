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

Blob storage containers in Azure are configured without explicitly setting their access level to 'private', which may leave them open to public access. This means anyone on the internet could potentially read or list blobs stored in the container.

## Impact

If exploited, sensitive data stored in the affected blob containers could be exposed to unauthorized users or the public. Attackers could access, download, or enumerate files, leading to data leaks, privacy breaches, and potential regulatory violations.

