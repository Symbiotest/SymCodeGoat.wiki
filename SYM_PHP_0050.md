# External Control of File Name or Path

| Property |  |
|:-----------|-------|
| Language | php |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-73: External Control of File Name or Path |
| OWASP | A01:2021 - Broken Access Control |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | low |

## Description

These functions can be used to read to content of the files if the data inside is user-controlled. Don't use the input directly or validate the data properly before passing it to these functions.

