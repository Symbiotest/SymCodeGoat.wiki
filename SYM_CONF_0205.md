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

The configuration allows Google Compute Engine instances to be created with public IP addresses, making them directly accessible from the internet. This increases the risk of unauthorized access to your instances.

## Impact

If exploited, attackers could connect to these exposed instances, potentially leading to data breaches, service disruption, or further compromise of your cloud environment. Publicly accessible instances are common targets for automated attacks and scanning.

