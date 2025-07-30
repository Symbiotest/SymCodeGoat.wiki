# Permissive List of Allowed Inputs

| Property |  |
|:-----------|-------|
| Language | ![typescript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-183: Permissive List of Allowed Inputs](https://cwe.mitre.org/data/definitions/183.html) |
| OWASP | A04:2021 - Insecure Design |
| Confidence Level | Low |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

The CORS domain regular expression uses an unescaped '.' character, which matches any character instead of just a literal dot. This can unintentionally allow requests from unauthorized or unexpected origins.

## Impact

If exploited, attackers could send cross-origin requests from malicious domains that match the overly broad pattern, potentially exposing sensitive data or enabling unauthorized actions on behalf of users. This weakens the access control protections provided by CORS.

