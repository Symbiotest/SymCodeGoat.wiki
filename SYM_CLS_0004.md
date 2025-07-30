# Use of Hard-coded Cryptographic Key

| Property |  |
|:-----------|-------|
| Language | apex |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | [CWE-321: Use of Hard-coded Cryptographic Key](https://cwe.mitre.org/data/definitions/321.html) |
| OWASP | A02:2021 - Cryptographic Failures |
| Confidence Level | Low |
| Impact Level | High |
| Likelihood Level | Low |

## Description

The rule makes sure you are using randomly generated IVs and keys for Crypto calls. Hard-coding these values greatly compromises the security of encrypted data.

