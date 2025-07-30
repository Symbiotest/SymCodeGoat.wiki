# Time-of-check Time-of-use (TOCTOU) Race Condition

| Property |  |
|:-----------|-------|
| Language | ![ocaml](https://img.shields.io/badge/OCaml-EC6813?logo=ocaml&logoColor=fff) |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | [CWE-367: Time-of-check Time-of-use (TOCTOU) Race Condition](https://cwe.mitre.org/data/definitions/367.html) |
| Confidence Level | Low |
| Impact Level | Medium |
| Likelihood Level | Medium |

## Description

Using Filename.temp_file can create temporary files in a way that allows attackers to replace them with malicious files or symlinks before your code opens them. This happens because the file is created and opened in separate steps, introducing a timing window.

## Impact

An attacker could exploit this race condition to read, modify, or hijack sensitive temporary files, potentially leading to data leaks, privilege escalation, or code execution. This may compromise application integrity and expose sensitive data or system resources.

