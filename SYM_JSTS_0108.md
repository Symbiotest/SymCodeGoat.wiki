# Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')

| Property |  |
|:-----------|-------|
| Language | javascript |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-79: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') |
| OWASP | A07:2017 - Cross-Site Scripting (XSS) |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

The code uses a variable with unknown or uncontrolled content inside a <script> tag. If this variable can be influenced by users, it may allow attackers to inject malicious JavaScript into your web page.

## Impact

If exploited, this vulnerability could let attackers execute arbitrary scripts in users' browsers, leading to data theft, session hijacking, or manipulation of the website. This can compromise user accounts, leak sensitive information, and damage user trust in your application.

