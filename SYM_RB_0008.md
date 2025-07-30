# Inadequate Encryption Strength

| Property |  |
|:-----------|-------|
| Language | ruby |
| Severity | ![high](https://img.shields.io/badge/High-important) |
| CWE | CWE-326: Inadequate Encryption Strength |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | high |
| Impact Level | medium |
| Likelihood Level | high |

## Description

The code is generating RSA encryption keys with a size smaller than 2048 bits, which does not meet current security standards and can be easily broken by attackers. Using weak key sizes undermines the effectiveness of encryption.

## Impact

Attackers could decrypt sensitive data, impersonate users, or tamper with protected information by exploiting the weak RSA keys. This exposes the application and its users to data breaches and loss of confidentiality, putting compliance and trust at risk.

