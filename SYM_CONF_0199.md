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

The Dataproc cluster is configured without restricting network access to internal IPs only, allowing it to receive a public IP address. This exposes the cluster to the public internet, increasing the risk of unauthorized access.

## Impact

If exploited, attackers could connect to the cluster over the internet, potentially gaining access to sensitive data or control over workloads running on the cluster. This exposure could lead to data breaches, service disruption, or unauthorized use of cloud resources.

