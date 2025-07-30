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

An Airtable API key was found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally expose, especially if the repository is shared or made public.

## Impact

If an attacker obtains this API key, they could access, modify, or delete data in your Airtable account. This can lead to data breaches, loss of sensitive information, and unauthorized actions within your organization's Airtable workspaces.

