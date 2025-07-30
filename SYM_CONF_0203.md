# Improper Access Control

| Property |  |
|:-----------|-------|
| Language | hcl |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-284: Improper Access Control |
| OWASP | A05:2017 - Broken Access Control |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

The subnetwork resource does not have 'private_ip_google_access' enabled, which prevents instances from accessing Google APIs and services using private IPs. This can force traffic over the public internet, reducing network security.

## Impact

Without private Google access, sensitive data from internal workloads may traverse public networks to reach Google services, increasing exposure to interception or unauthorized access. This weakens the security posture of cloud resources and may violate compliance requirements.

