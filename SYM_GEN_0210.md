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

A Grafana service account token was found hard-coded in the source code. Storing credentials directly in code exposes them to anyone with access to the repository, increasing the risk of leaks.

## Impact

If an attacker obtains this token, they could access or control Grafana services, potentially viewing sensitive dashboards, modifying configurations, or escalating privileges. This can lead to data breaches, unauthorized changes, and compromise of monitoring infrastructure.

