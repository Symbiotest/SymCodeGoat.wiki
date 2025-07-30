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

The Cloud Run service is configured to grant access to 'allUsers' or 'allAuthenticatedUsers', making it publicly accessible to anyone on the internet or any authenticated Google user. This exposes your service to unauthorized access.

## Impact

If exploited, anyone—even without proper permissions—could invoke your Cloud Run service, potentially leaking sensitive data or allowing misuse of backend functionality. This increases the risk of data breaches, unauthorized actions, and abuse of your cloud resources.

