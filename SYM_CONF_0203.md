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

The subnetwork resource does not have 'private_ip_google_access' enabled, which prevents instances from accessing Google APIs and services using private IPs. This can force traffic over the public internet, reducing network security.

## Impact

Without private Google access, sensitive data from internal workloads may traverse public networks to reach Google services, increasing exposure to interception or unauthorized access. This weakens the security posture of cloud resources and may violate compliance requirements.

