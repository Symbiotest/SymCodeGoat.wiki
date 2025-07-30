# Use of Insufficiently Random Values

| Property |  |
|:-----------|-------|
| Language | scala |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-330: Use of Insufficiently Random Values |
| OWASP | A02:2021 - Cryptographic Failures |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | low |

## Description

The code uses scala.util.Random to generate random values, which are predictable and not suitable for security-sensitive operations like tokens or passwords. Instead, a cryptographically secure random number generator should be used.

## Impact

If predictable random values are used in things like CSRF tokens or password resets, attackers could guess or reproduce these values, leading to account takeover, unauthorized access, or compromise of sensitive data.

