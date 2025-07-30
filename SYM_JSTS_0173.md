# Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')

| Property |  |
|:-----------|-------|
| Language | javascript |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-79: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') |
| OWASP | A07:2017 - Cross-Site Scripting (XSS) |
| Confidence Level | medium |
| Impact Level | medium |
| Likelihood Level | low |

## Description

Using $sce.trustAs or $sce.trustAsHtml in Angular with user-provided data can allow malicious content to be marked as safe, potentially leading to cross-site scripting (XSS) attacks. This happens if input is not properly sanitized before being trusted.

## Impact

If exploited, attackers could inject and execute malicious scripts in users’ browsers, leading to data theft, account compromise, or unauthorized actions on behalf of users. This undermines user trust and can expose sensitive information or functionality to attackers.

