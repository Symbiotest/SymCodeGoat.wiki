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

A Kolide API key appears to be hard-coded or exposed in your codebase. Exposing secret credentials in source code can allow unauthorized access to Kolide services.

## Impact

If this API key is leaked, attackers could gain control over your Kolide instance, potentially accessing sensitive data, executing commands, or altering configurations. This may lead to data breaches, unauthorized activity, or loss of control over your infrastructure.

