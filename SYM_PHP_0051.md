# Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal')

| Property |  |
|:-----------|-------|
| Language | php |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-22: Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') |
| OWASP | A01:2021 - Broken Access Control |
| Confidence Level | low |
| Impact Level | high |
| Likelihood Level | low |

## Description

These functions can lead to Local File Inclusion (LFI) or Remote File Inclusion (RFI) if the data inside is user-controlled. Validate the data properly before passing it to these functions.

