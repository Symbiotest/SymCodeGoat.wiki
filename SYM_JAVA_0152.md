# Relative Path Traversal

| Property |  |
|:-----------|-------|
| Language | java |
| Severity | ![high](https://img.shields.io/badge/High-important) |
| CWE | CWE-23: Relative Path Traversal |
| OWASP | A01:2021 - Broken Access Control |
| Confidence Level | high |
| Impact Level | high |
| Likelihood Level | medium |

## Description

User input is being used directly to construct file paths without validation or sanitization. This allows attackers to manipulate the path, potentially accessing files outside intended directories (e.g., using '../').

## Impact

If exploited, an attacker could read, overwrite, or delete sensitive files on the server by navigating the filesystem, leading to data breaches, application compromise, or denial of service. This can expose confidential information or disrupt business operations.

