# Improper Restriction of XML External Entity Reference

| Property |  |
|:-----------|-------|
| Language | ![javascript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000) |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | [CWE-611: Improper Restriction of XML External Entity Reference](https://cwe.mitre.org/data/definitions/611.html) |
| OWASP | A04:2017 - XML External Entities (XXE) |
| Confidence Level | Medium |
| Impact Level | Medium |
| Likelihood Level | Medium |

## Description

The application passes user-supplied data directly to the XML parser (using node-expat) without proper validation or sanitization. This can allow attackers to craft malicious XML that the parser processes unsafely.

## Impact

If exploited, attackers could read sensitive files from your server, access internal resources, or trigger denial of service by abusing XML External Entity (XXE) processing. This can lead to data breaches, information leakage, or service disruption.

