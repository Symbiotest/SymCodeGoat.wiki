# Active Debug Code

| Property |  |
|:-----------|-------|
| Language | apex |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-489: Active Debug Code |
| Confidence Level | high |
| Impact Level | medium |
| Likelihood Level | low |

## Description

In addition to debug statements potentially logging data excessively, debug statements also contribute to longer transactions and consume Apex CPU time even when debug logs are not being captured.

