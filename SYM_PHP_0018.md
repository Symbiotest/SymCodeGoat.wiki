# Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion')

| Property |  |
|:-----------|-------|
| Language | ![php](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-98: Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion')](https://cwe.mitre.org/data/definitions/98.html) |
| OWASP | A03:2021 - Injection |
| Confidence Level | Low |
| Impact Level | Medium |
| Likelihood Level | Low |

## Description

Including files in PHP using variables that can be influenced by user input is unsafe. This allows attackers to specify which files are loaded, potentially exposing sensitive data or executing unwanted code. Always use a fixed list of files or thoroughly validate and sanitize all user input before including files.

## Impact

If exploited, attackers could read sensitive files from the server (like configuration files or passwords), or in some setups, even execute malicious code. This can lead to data breaches, server compromise, or a full takeover of the application.

