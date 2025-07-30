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

The API Management service is not configured to use a virtual network, which means its endpoints are exposed to the public internet instead of being isolated within a private network.

## Impact

Without virtual network integration, API Management services are more accessible to unauthorized users, increasing the risk of unauthorized access, data exposure, and potential attacks from the internet. This can compromise sensitive APIs and internal resources.

