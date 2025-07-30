# Inadequate Encryption Strength

| Property |  |
|:-----------|-------|
| Language | ![hcl](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-326: Inadequate Encryption Strength](https://cwe.mitre.org/data/definitions/326.html) |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | Low |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

The AWS WorkSpaces root volume is not encrypted, meaning data stored on it is left unprotected at rest. This exposes sensitive information if the storage is accessed by unauthorized users.

## Impact

Without encryption, attackers or insiders who gain access to the underlying storage could read, copy, or steal sensitive data from the root volume. This increases the risk of data breaches and may lead to regulatory non-compliance.

