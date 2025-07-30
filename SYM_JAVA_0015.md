# Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection')

| Property |  |
|:-----------|-------|
| Language | scala |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-78: Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') |
| OWASP | A01:2017 - Injection |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | low |

## Description

The code runs external system commands using dynamic strings with sys.process (like `command.!` or `command.!!`), which can allow untrusted input to control the executed command. This makes the application vulnerable to command injection attacks.

## Impact

If exploited, an attacker could execute arbitrary system commands on the server, potentially gaining access to sensitive data, modifying files, or taking control of the system. This may lead to data breaches, service disruption, or a full system compromise.

