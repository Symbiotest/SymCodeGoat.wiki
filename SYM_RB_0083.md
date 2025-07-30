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

The code sends HTTP requests to URLs using 'http://' instead of 'https://', meaning the data is transmitted without encryption. This exposes any information sent or received to interception by attackers.

## Impact

Sensitive data such as login credentials, personal information, or session tokens can be intercepted and read by attackers on the network. This can lead to account compromise, data theft, and severe privacy violations for users or the organization.

