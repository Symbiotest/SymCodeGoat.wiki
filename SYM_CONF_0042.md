# Uncontrolled Search Path Element

| Property |  |
|:-----------|-------|
| Language | json |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-427: Uncontrolled Search Path Element |
| OWASP | A05:2021 - Security Misconfiguration |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

Package dependencies with variant versions may lead to dependency hijack and confusion attacks. Better to specify an exact version or use package-lock.json for a specific version of the package.

