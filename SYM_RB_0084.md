# Cleartext Transmission of Sensitive Information

| Property |  |
|:-----------|-------|
| Language | ruby |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-319: Cleartext Transmission of Sensitive Information |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | medium |
| Impact Level | medium |
| Likelihood Level | medium |

## Description

The code creates or connects to a Telnet server, which transmits all data—including credentials—in clear text without encryption. This makes sensitive information vulnerable to interception by attackers.

## Impact

If exploited, attackers can easily capture usernames, passwords, and other confidential data sent over the network. This could lead to unauthorized access, data theft, or further compromise of your systems and users.

