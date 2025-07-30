# Use of a Broken or Risky Cryptographic Algorithm

| Property |  |
|:-----------|-------|
| Language | python |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-327: Use of a Broken or Risky Cryptographic Algorithm |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | medium |
| Impact Level | medium |
| Likelihood Level | low |

## Description

The code uses an encryption mode like CBC, CTR, CFB, or OFB without adding message authentication. This means encrypted data can be tampered with or altered by attackers without detection.

## Impact

If exploited, attackers could modify or corrupt encrypted data, potentially leading to unauthorized access, data exposure, or application errors. This can compromise sensitive information and undermine the security of the entire system.

