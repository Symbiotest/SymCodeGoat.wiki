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

A Slack API token has been found in the codebase. Storing sensitive credentials like Slack tokens in code makes them accessible to anyone with code access, which is insecure.

## Impact

If an attacker obtains this token, they could access your Slack workspace, read or send messages, and perform actions as if they were an authorized user or bot. This could lead to data leaks, unauthorized command execution, or disruption of team communications.

