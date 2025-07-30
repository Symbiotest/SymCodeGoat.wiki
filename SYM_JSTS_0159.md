# Cryptographic Issues

| Property |  |
|:-----------|-------|
| Language | javascript |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-310: CWE CATEGORY: Cryptographic Issues |
| OWASP | A02:2021 - Cryptographic Failures |
| Confidence Level | medium |
| Impact Level | medium |
| Likelihood Level | medium |

## Description

The call to 'createDecipheriv' with the Galois Counter Mode (GCM) mode of operation is missing an expected authentication tag length. If the expected authentication tag length is not specified or otherwise checked, the application might be tricked into verifying a shorter-than-expected authentication tag. This can be abused by an attacker to spoof ciphertexts or recover the implicit authentication key of GCM, allowing arbitrary forgeries.

