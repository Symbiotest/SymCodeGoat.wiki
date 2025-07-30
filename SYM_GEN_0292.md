# Use of Hard-coded Credentials

| Property |  |
|:-----------|-------|
| Language | regex |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-798: Use of Hard-coded Credentials |
| OWASP | A07:2021 - Identification and Authentication Failures |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | low |

## Description

A New Relic Insert Key has been found hard-coded in the source code. Storing sensitive credentials directly in code makes it easy for them to be accidentally exposed or accessed by unauthorized users.

## Impact

If this key is leaked, attackers could send fake or malicious data to your New Relic account, potentially corrupting monitoring data or incurring unexpected costs. This may also lead to broader compromise if attackers leverage the key to gain further insights into your infrastructure or operations.

