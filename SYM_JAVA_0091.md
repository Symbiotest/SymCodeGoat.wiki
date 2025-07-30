# Incorrect Default Permissions

| Property |  |
|:-----------|-------|
| Language | java |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-276: Incorrect Default Permissions](https://cwe.mitre.org/data/definitions/276.html) |
| OWASP | A01:2021 - Broken Access Control |
| Confidence Level | Low |
| Impact Level | Medium |
| Likelihood Level | Low |

## Description

The code sets file permissions that allow all users to read, write, or execute files, which is more access than typically needed. This exposes sensitive files or executables to unauthorized access or modification.

## Impact

Attackers or unauthorized users could read confidential data, modify configuration or program files, or execute scripts and binaries they shouldn't have access to. This can lead to data leaks, privilege escalation, or even compromise of the entire application or system.

