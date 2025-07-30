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

A Twilio API key has been found directly in the codebase. Storing secret credentials in source code exposes them to anyone with code access, making it easy for attackers to misuse your Twilio account.

## Impact

If an attacker obtains this API key, they could send messages, make calls, or access sensitive Twilio data using your account. This could lead to financial loss, unauthorized access to communications, and potential abuse of your organization's services.

