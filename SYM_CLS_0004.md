# Use of Hard-coded Cryptographic Key

| Property |  |
|:-----------|-------|
| Language | apex |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-321: Use of Hard-coded Cryptographic Key |
| OWASP | A02:2021 - Cryptographic Failures |
| Confidence Level | low |
| Impact Level | high |
| Likelihood Level | low |

## Description

The rule makes sure you are using randomly generated IVs and keys for Crypto calls. Hard-coding these values greatly compromises the security of encrypted data.

