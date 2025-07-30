# Improper Control of Generation of Code ('Code Injection')

| Property |  |
|:-----------|-------|
| Language | java |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-94: Improper Control of Generation of Code ('Code Injection') |
| OWASP | A03:2021 - Injection |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

User-controlled data is being passed directly to a ScriptEngine's eval() method, which allows dynamic code execution. This means attackers could inject and run arbitrary code if they control the input.

## Impact

If exploited, an attacker could execute malicious code within your application's environment, potentially gaining unauthorized access, stealing data, or taking control of the server. This can lead to full system compromise and significant data breaches.

