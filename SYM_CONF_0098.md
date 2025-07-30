# Permissive Cross-domain Policy with Untrusted Domains

| Property |  |
|:-----------|-------|
| Language | ![hcl](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-942: Permissive Cross-domain Policy with Untrusted Domains](https://cwe.mitre.org/data/definitions/942.html) |
| OWASP | A05:2021 - Security Misconfiguration |
| Confidence Level | Low |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

The configuration allows all external origins ('*') to access your Azure App Service via CORS. This means any website can make requests to your app, exposing it to potential abuse.

## Impact

If exploited, malicious websites could interact with your app's APIs, potentially stealing sensitive data or performing unauthorized actions on behalf of users. This weakens your app's defenses and increases the risk of data leaks or account compromise.

