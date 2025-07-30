# Cleartext Transmission of Sensitive Information

| Property |  |
|:-----------|-------|
| Language | ![python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-319: Cleartext Transmission of Sensitive Information](https://cwe.mitre.org/data/definitions/319.html) |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | Medium |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

The code is making HTTP requests using 'http://' instead of 'https://', which means data sent and received is not encrypted. This exposes any transmitted information to potential interception.

## Impact

Unencrypted HTTP requests can allow attackers to eavesdrop on sensitive data, such as authentication tokens or user information, leading to data breaches or account compromise. This can undermine user privacy and the security of your application.

