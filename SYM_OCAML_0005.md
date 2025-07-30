# Path Traversal

| Property |  |
|:-----------|-------|
| Language | ocaml |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-35: Path Traversal |
| Confidence Level | low |
| Impact Level | medium |
| Likelihood Level | medium |

## Description

Using Filename.concat with data from users or external sources can allow attackers to craft file paths that access files or directories outside the intended location. This makes the application vulnerable to directory traversal attacks.

## Impact

If exploited, an attacker could read, modify, or overwrite sensitive files on the server by manipulating file paths. This could lead to data breaches, unauthorized access, or disruption of critical application functionality.

