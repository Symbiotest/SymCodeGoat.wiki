# Unprotected Transport of Credentials

| Property |  |
|:-----------|-------|
| Language | python |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-523: Unprotected Transport of Credentials |
| OWASP | A02:2017 - Broken Authentication |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

The code sends authentication credentials over plain HTTP, which does not encrypt the data. This means usernames and passwords can be intercepted by anyone monitoring the network.

## Impact

If exploited, attackers can capture login credentials in transit, leading to unauthorized access to user accounts or sensitive systems. This compromises user privacy and can result in data breaches or further attacks within your application or organization.

