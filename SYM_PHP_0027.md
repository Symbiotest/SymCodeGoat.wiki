# Deserialization of Untrusted Data

| Property |  |
|:-----------|-------|
| Language | php |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-502: Deserialization of Untrusted Data |
| OWASP | A08:2017 - Insecure Deserialization |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

Using PHP's unserialize() function on data that can be controlled by users is dangerous because it allows attackers to inject specially crafted input. This can cause the application to execute malicious code or behave unexpectedly.

## Impact

If exploited, attackers could execute arbitrary code, escalate privileges, or manipulate application data, potentially leading to data breaches, server compromise, or complete takeover of the application. This threatens both user data and overall system integrity.

