# Use of a Broken or Risky Cryptographic Algorithm

| Property |  |
|:-----------|-------|
| Language | ruby |
| Severity | ![high](https://img.shields.io/badge/High-important) |
| CWE | CWE-327: Use of a Broken or Risky Cryptographic Algorithm |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | medium |
| Impact Level | medium |
| Likelihood Level | high |

## Description

The code uses the MD5 algorithm to hash passwords, which is not secure because MD5 can be quickly cracked with modern tools. Instead, use a stronger password hashing algorithm like bcrypt.

## Impact

If this vulnerability is present, attackers could easily recover user passwords if they gain access to the hashed password database. This can lead to unauthorized account access, data breaches, and compromised user information.

