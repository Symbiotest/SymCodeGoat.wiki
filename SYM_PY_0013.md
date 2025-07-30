# Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection')

| Property |  |
|:-----------|-------|
| Language | ![python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=fff) |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | [CWE-78: Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection')](https://cwe.mitre.org/data/definitions/78.html) |
| OWASP | A01:2017 - Injection |
| Confidence Level | Medium |
| Impact Level | Medium |
| Likelihood Level | Medium |

## Description

User input from HTTP requests is being passed directly to Python's os.exec* functions to spawn system processes. This allows attackers to control system commands executed by the application, making it highly insecure.

## Impact

An attacker could execute arbitrary system commands on the server, leading to data theft, server compromise, or complete system takeover. This can result in loss of sensitive data, service disruption, and significant reputational or financial damage.

