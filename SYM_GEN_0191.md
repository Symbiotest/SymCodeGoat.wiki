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

A Clojars API token was found hard-coded in the source code. Storing credentials directly in code makes them easy to accidentally expose, especially if the code is shared or published.

## Impact

If an attacker gains access to this API token, they could publish, modify, or delete packages on your behalf or access sensitive information in your Clojars account. This could lead to unauthorized changes, package hijacking, or loss of trust in your software supply chain.

