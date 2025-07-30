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

A Google OAuth access token has been found in your code or configuration files. Storing access tokens in source code can expose sensitive credentials to anyone with code access, including unintended parties.

## Impact

If an attacker obtains this token, they could access Google services or user data on behalf of your application, potentially leading to unauthorized data exposure, account compromise, or misuse of cloud resources.

