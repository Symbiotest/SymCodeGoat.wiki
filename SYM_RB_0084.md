# Cleartext Transmission of Sensitive Information

| Property |  |
|:-----------|-------|
| Language | ![ruby](https://img.shields.io/badge/Ruby-CC342D?logo=ruby&logoColor=fff) |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | [CWE-319: Cleartext Transmission of Sensitive Information](https://cwe.mitre.org/data/definitions/319.html) |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | Medium |
| Impact Level | Medium |
| Likelihood Level | Medium |

## Description

The code creates or connects to a Telnet server, which transmits all data—including credentials—in clear text without encryption. This makes sensitive information vulnerable to interception by attackers.

## Impact

If exploited, attackers can easily capture usernames, passwords, and other confidential data sent over the network. This could lead to unauthorized access, data theft, or further compromise of your systems and users.

