# Improper Control of Generation of Code ('Code Injection')

| Property |  |
|:-----------|-------|
| Language | ![javascript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000) |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | [CWE-94: Improper Control of Generation of Code ('Code Injection')](https://cwe.mitre.org/data/definitions/94.html) |
| OWASP | A03:2021 - Injection |
| Confidence Level | Low |
| Impact Level | High |
| Likelihood Level | Low |

## Description

Untrusted user input is being passed directly into the 'sandbox' context of vm2 or NodeVM. This allows users to control the execution environment, which can lead to code injection vulnerabilities.

## Impact

An attacker could manipulate the sandbox environment to execute arbitrary code, potentially escaping the sandbox, accessing sensitive data, or taking control of the server. This puts your application and its users at serious risk of data breaches or server compromise.

