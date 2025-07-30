# Cleartext Transmission of Sensitive Information

| Property |  |
|:-----------|-------|
| Language | ![python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-319: Cleartext Transmission of Sensitive Information](https://cwe.mitre.org/data/definitions/319.html) |
| OWASP | A03:2017 - Sensitive Data Exposure |
| Confidence Level | Low |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

The code is downloading data over an unsecured HTTP connection using 'URLopener.retrieve'. This exposes the data in transit to interception or tampering because the connection is not encrypted.

## Impact

Attackers on the network could intercept or modify the files being downloaded, leading to data leaks or potentially malicious content being injected. This can compromise sensitive information and the integrity of your application.

