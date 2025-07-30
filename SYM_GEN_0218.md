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

A Twitch API token has been found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally leak or expose, which is unsafe.

## Impact

If an attacker gains access to the exposed token, they could use it to impersonate your application, access or modify Twitch account data, or perform unauthorized actions. This can lead to account compromise, data breaches, or abuse of your platform’s integrations.

