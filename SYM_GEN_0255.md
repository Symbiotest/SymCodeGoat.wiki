# Use of Hard-coded Credentials

| Property |  |
|:-----------|-------|
| Language | regex |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-798: Use of Hard-coded Credentials](https://cwe.mitre.org/data/definitions/798.html) |
| OWASP | A07:2021 - Identification and Authentication Failures |
| Confidence Level | Low |
| Impact Level | Medium |
| Likelihood Level | Low |

## Description

Zendesk API secret keys were found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally expose in version control or shared codebases.

## Impact

If an attacker obtains these hard-coded Zendesk credentials, they could gain unauthorized access to your Zendesk account, potentially reading or modifying customer data, sending requests on your behalf, or disrupting support operations.

