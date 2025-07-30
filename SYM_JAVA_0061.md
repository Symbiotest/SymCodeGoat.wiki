# Inadequate Encryption Strength

| Property |  |
|:-----------|-------|
| Language | java |
| Severity | ![high](https://img.shields.io/badge/High-important) |
| CWE | CWE-326: Inadequate Encryption Strength |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | high |
| Impact Level | medium |
| Likelihood Level | high |

## Description

The code uses the Blowfish encryption algorithm with a key size smaller than 128 bits, which is not strong enough to protect sensitive data. Weak keys make the encryption much easier to break.

## Impact

Attackers could decrypt or manipulate confidential data by exploiting the weak encryption, leading to data breaches or unauthorized access. This puts sensitive user information and business data at risk, potentially resulting in regulatory violations or loss of trust.

