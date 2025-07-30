# Uncontrolled Search Path Element

| Property |  |
|:-----------|-------|
| Language | ![json](https://img.shields.io/badge/JSON-000?logo=json&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-427: Uncontrolled Search Path Element](https://cwe.mitre.org/data/definitions/427.html) |
| OWASP | A05:2021 - Security Misconfiguration |
| Confidence Level | Low |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

Package dependencies with variant versions may lead to dependency hijack and confusion attacks. Better to specify an exact version or use package-lock.json for a specific version of the package.

