# Server-Side Request Forgery (SSRF)

| Property |  |
|:-----------|-------|
| Language | ![javascript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-918: Server-Side Request Forgery (SSRF)](https://cwe.mitre.org/data/definitions/918.html) |
| OWASP | A10:2021 - Server-Side Request Forgery (SSRF) |
| Confidence Level | Low |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

Passing untrusted user input directly to the wkhtmltoimage library allows attackers to control what resources the server accesses. This can lead to the server making unintended requests on behalf of the attacker.

## Impact

If exploited, an attacker could trick the server into accessing internal services or sensitive resources, potentially exposing confidential data or enabling further attacks inside your network. This can result in data breaches or compromise of internal systems.

