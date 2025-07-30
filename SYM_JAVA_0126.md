# Improper Certificate Validation

| Property |  |
|:-----------|-------|
| Language | java |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-295: Improper Certificate Validation |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

The code uses a TrustManager that does not properly validate SSL/TLS certificates, effectively accepting any certificate as trusted. This disables certificate verification and allows insecure connections.

## Impact

Attackers could intercept or tamper with sensitive data by performing man-in-the-middle attacks, since the application will trust any server certificate. This exposes users to data theft, credential compromise, and other serious security risks.

