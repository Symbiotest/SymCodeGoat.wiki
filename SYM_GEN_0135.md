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

A Mailgun signing key has been found hard-coded in the source code. Storing API credentials directly in code exposes them to anyone with access to the repository, increasing the risk of accidental leaks.

## Impact

If an attacker obtains this key, they could send emails or access your Mailgun account, potentially leading to spam, phishing attacks, or unauthorized use of your email services. This can damage your organization's reputation and compromise user data.

