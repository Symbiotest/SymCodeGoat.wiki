# Deserialization of Untrusted Data

| Property |  |
|:-----------|-------|
| Language | php |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-502: Deserialization of Untrusted Data |
| OWASP | A03:2021 - Injection |
| Confidence Level | low |
| Impact Level | high |
| Likelihood Level | low |

## Description

If the data used inside the patterns are directly used without proper sanitization, then this could lead to PHP Object Injection. Do not use these function with user-supplied input, use JSON functions instead.

