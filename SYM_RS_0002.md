# Improper Certificate Validation

| Property |  |
|:-----------|-------|
| Language | ![rust](https://img.shields.io/badge/Rust-000?logo=rust&logoColor=fff) |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | [CWE-295: Improper Certificate Validation](https://cwe.mitre.org/data/definitions/295.html) |
| Confidence Level | High |
| Impact Level | Medium |
| Likelihood Level | Low |

## Description

Disabling SSL certificate verification (using SSL_VERIFY_NONE) means the application will accept any server certificate, even if it's invalid or malicious. This undermines the security of encrypted connections.

## Impact

Attackers could intercept or manipulate sensitive data by performing man-in-the-middle (MitM) attacks, potentially leading to credential theft, data leakage, or injection of malicious content. This exposes users and the organization to serious security risks.

