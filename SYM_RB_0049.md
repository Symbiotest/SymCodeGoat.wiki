# Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')

| Property |  |
|:-----------|-------|
| Language | ruby |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-79: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') |
| OWASP | A07:2017 - Cross-Site Scripting (XSS) |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | low |

## Description

Using 'html_safe()' in Ruby on Rails tells the framework to trust the input and skip HTML escaping, which can let unsafe content be rendered directly in the browser. If this method is called on data that comes from users or other external sources, it can create a serious security risk.

## Impact

If exploited, attackers can inject malicious scripts into your web pages (Cross-Site Scripting/XSS), potentially stealing user data, hijacking sessions, or defacing your site. This can lead to data breaches, loss of user trust, and regulatory or reputational consequences for your organization.

