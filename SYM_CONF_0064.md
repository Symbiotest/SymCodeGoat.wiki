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

The MySQL server is configured to allow public network access, meaning anyone on the internet can attempt to connect. This exposes the database to unauthorized access and increases the risk of attacks.

## Impact

If public access is enabled, attackers could discover and attempt to exploit your MySQL server, leading to potential data breaches, data loss, or unauthorized data manipulation. This can compromise sensitive information and disrupt business operations.

