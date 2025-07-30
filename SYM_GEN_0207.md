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

A GitHub fine-grained personal access token is hard-coded directly in the source code. Storing credentials in code makes them easy to accidentally expose or leak, especially if the repository is shared or made public.

## Impact

If an attacker obtains this token, they could access or manipulate your GitHub resources as permitted by the token's scope. This could lead to unauthorized code changes, data theft, or further compromise of your organization's repositories.

