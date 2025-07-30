# Creating Debug Binary

| Property |  |
|:-----------|-------|
| Language | generic |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-11: ASP.NET Misconfiguration: Creating Debug Binary |
| OWASP | A05:2021 - Security Misconfiguration |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

ASP.NET applications built with `debug` set to true in production may leak debug information to attackers. Debug mode also affects performance and reliability. Set `debug` to `false` or remove it from `<compilation ... />`

