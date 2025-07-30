# Cleartext Transmission of Sensitive Information

| Property |  |
|:-----------|-------|
| Language | html |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-319: Cleartext Transmission of Sensitive Information |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | high |
| Impact Level | low |
| Likelihood Level | low |

## Description

The code includes links that use the unsecured HTTP protocol instead of HTTPS. This means any data sent or received through these links can be intercepted or tampered with by attackers.

## Impact

If users follow HTTP links, sensitive information like login credentials or personal details could be exposed to eavesdroppers on the network. Attackers might intercept or alter the content, leading to data theft, account compromise, or malicious redirection.

