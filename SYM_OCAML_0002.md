# Use of Weak Hash (4.12)

| Property |  |
|:-----------|-------|
| Language | ![ocaml](https://img.shields.io/badge/OCaml-EC6813?logo=ocaml&logoColor=fff) |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | [CWE-328: Use of Weak Hash (4.12)](https://cwe.mitre.org/data/definitions/328412.html) |
| Confidence Level | Low |
| Impact Level | Medium |
| Likelihood Level | Medium |

## Description

The OCaml Digest module uses the outdated MD5 hashing algorithm, which is no longer considered secure. Using it for hashing sensitive data can expose your application to security risks.

## Impact

Attackers could exploit weaknesses in MD5 to create hash collisions, allowing them to bypass integrity checks, tamper with data, or impersonate users. This can lead to data breaches, unauthorized access, or other serious security issues.

