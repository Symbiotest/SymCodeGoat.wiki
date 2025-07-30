# Improper Control of Generation of Code ('Code Injection')

| Property |  |
|:-----------|-------|
| Language | ![ruby](https://img.shields.io/badge/Ruby-CC342D?logo=ruby&logoColor=fff) |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | [CWE-94: Improper Control of Generation of Code ('Code Injection')](https://cwe.mitre.org/data/definitions/94.html) |
| OWASP | A03:2021 - Injection |
| Confidence Level | Medium |
| Impact Level | Medium |
| Likelihood Level | Medium |

## Description

The code passes user-controlled input—such as values from cookies, parameters, or request environment—directly to Ruby reflection methods like `tap`, `method`, or `to_proc`. This allows attackers to influence how methods are called or executed, making the application vulnerable to code injection.

## Impact

If exploited, an attacker could execute arbitrary Ruby code or alter the program's behavior, potentially leading to data theft, unauthorized actions, or full system compromise. This can result in serious breaches of application integrity and confidentiality.

