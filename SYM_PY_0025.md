# Inefficient Regular Expression Complexity

| Property |  |
|:-----------|-------|
| Language | python |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-1333: Inefficient Regular Expression Complexity |
| OWASP | A06:2017 - Security Misconfiguration |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | low |

## Description

The code uses a regular expression that may be inefficient or vulnerable to excessive backtracking, which can slow down or hang your application when processing certain input. This makes your regex susceptible to denial of service attacks.

## Impact

An attacker could send specially crafted input that causes your application to become unresponsive or crash, leading to lost availability and potential service downtime. This could disrupt users and make your application unreliable or unavailable.

