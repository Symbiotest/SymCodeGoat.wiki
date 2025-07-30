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

The CORS configuration for this S3 bucket allows any website to access its resources by setting allowed_origins to '*'. This means requests from any domain are permitted, which is insecure.

## Impact

An attacker could interact with your bucket from any malicious website, potentially exposing sensitive data, enabling unauthorized data downloads, or making your resources vulnerable to misuse. This weakens access control and can lead to data leakage or abuse.

