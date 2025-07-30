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

A Mailgun public API key has been hard-coded directly into the source code. Storing credentials in code can expose sensitive keys if the codebase is shared or made public.

## Impact

If attackers gain access to this key, they could send emails or perform unauthorized actions through your Mailgun account, potentially leading to spam, phishing, or misuse of your email infrastructure. This could result in service disruption, reputational damage, or account compromise.

