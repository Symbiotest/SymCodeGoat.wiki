# Authentication Bypass by Alternate Name

| Property |  |
|:-----------|-------|
| Language | go |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-289: Authentication Bypass by Alternate Name |
| Confidence Level | medium |
| Impact Level | medium |
| Likelihood Level | low |

## Description

Variable $VAR is assigned from two different sources: '$Y' and '$R'. Make sure this is intended, as this could cause logic bugs if they are treated as they are the same object.

