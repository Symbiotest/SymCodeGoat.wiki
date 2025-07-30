# Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')

| Property |  |
|:-----------|-------|
| Language | generic |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-79: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') |
| OWASP | A07:2017 - Cross-Site Scripting (XSS) |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | low |

## Description

Using the {% blocktranslate %} or {% blocktrans %} tags in Django templates without escaping allows translators to insert unescaped HTML or scripts into rendered pages. This can lead to malicious code being executed if the translation contains harmful content.

## Impact

If exploited, attackers could inject scripts through translation files, resulting in cross-site scripting (XSS) attacks. This may compromise user data, allow account hijacking, or let attackers perform unauthorized actions as other users, undermining the application's security and user trust.

