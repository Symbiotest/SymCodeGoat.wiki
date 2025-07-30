# Improper Restriction of XML External Entity Reference

| Property |  |
|:-----------|-------|
| Language | ![javascript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000) |
| Severity | ![critical](https://img.shields.io/badge/Critical-critical) |
| CWE | [CWE-611: Improper Restriction of XML External Entity Reference](https://cwe.mitre.org/data/definitions/611.html) |
| OWASP | A04:2017 - XML External Entities (XXE) |
| Confidence Level | High |
| Impact Level | High |
| Likelihood Level | High |

## Description

User-provided XML input is being parsed with the libxml library while the 'noent' option is set to true. This setting allows external entities within the XML to be processed, opening the door to XML External Entity (XXE) attacks.

## Impact

If exploited, attackers can read sensitive files from your server, perform server-side request forgery (SSRF), or disclose internal system information. This can lead to data breaches, unauthorized access, or compromise of backend infrastructure.

