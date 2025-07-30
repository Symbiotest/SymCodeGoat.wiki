# Use of a Broken or Risky Cryptographic Algorithm

| Property |  |
|:-----------|-------|
| Language | python |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-327: Use of a Broken or Risky Cryptographic Algorithm |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | high |
| Impact Level | medium |
| Likelihood Level | low |

## Description

The code is using DES or Triple DES (3DES) encryption algorithms, which are outdated and no longer secure. These algorithms can be easily broken, putting encrypted data at risk.

## Impact

Attackers could decrypt sensitive information, such as passwords or personal data, leading to data breaches or unauthorized access. This could expose users and the organization to privacy violations, financial loss, or regulatory penalties.

