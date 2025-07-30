# Inefficient Regular Expression Complexity

| Property |  |
|:-----------|-------|
| Language | javascript |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-1333: Inefficient Regular Expression Complexity |
| OWASP | A05:2021 - Security Misconfiguration |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | medium |

## Description

The code creates regular expressions using input that isn't hardcoded, such as function arguments. This allows user-controlled values to define regex patterns, which can introduce security risks if not validated.

## Impact

An attacker could supply a specially crafted regular expression that causes excessive processing time (ReDoS), potentially freezing or severely slowing down your application. This can lead to denial of service, impacting availability for legitimate users.

