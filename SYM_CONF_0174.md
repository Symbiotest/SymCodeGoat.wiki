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

The Google Kubernetes Engine (GKE) cluster configuration is missing VPC Flow Logs and intranode visibility. Without these settings, network traffic within and between nodes is not captured for monitoring or auditing.

## Impact

If exploited, this lack of visibility can let attackers move laterally or access sensitive data within the cluster without detection. It makes it harder to investigate incidents, detect suspicious activity, and comply with security policies.

