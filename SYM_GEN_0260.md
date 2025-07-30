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

GitLab Personal Access Tokens (PATs) are hard-coded in the source code. Storing sensitive credentials directly in code exposes them to anyone with code access, increasing the risk of accidental leaks.

## Impact

If attackers obtain a hard-coded GitLab PAT, they can access your GitLab account or repositories, potentially leading to source code theft, unauthorized changes, or exposure of confidential data. This could compromise your organization's security and integrity.

