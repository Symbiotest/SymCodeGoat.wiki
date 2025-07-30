# Insufficient Logging

| Property |  |
|:-----------|-------|
| Language | ![hcl](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-778: Insufficient Logging](https://cwe.mitre.org/data/definitions/778.html) |
| OWASP | A10:2017 - Insufficient Logging & Monitoring |
| Confidence Level | Low |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

The App Service resource in Azure is missing HTTP logging in its configuration. Without HTTP logging enabled, important request and response data will not be recorded for monitoring or troubleshooting.

## Impact

If HTTP logs are not collected, it becomes difficult to detect, investigate, or respond to suspicious activity or security incidents. Attack attempts, unauthorized access, or misconfigurations may go unnoticed, putting the application and sensitive data at risk.

