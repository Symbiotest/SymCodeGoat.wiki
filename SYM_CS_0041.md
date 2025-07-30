# Use of Incorrectly-Resolved Name or Reference

| Property |  |
|:-----------|-------|
| Language | csharp |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-706: Use of Incorrectly-Resolved Name or Reference |
| OWASP | A01:2021 - Broken Access Control |
| Confidence Level | medium |
| Impact Level | low |
| Likelihood Level | low |

## Description

Binding an HttpListener to wildcard addresses (like http://*/ or http://+:) allows the application to accept requests from any network interface or hostname. This can unintentionally expose your service to untrusted networks or hosts.

## Impact

An attacker could access or route traffic to your application from unexpected sources, potentially bypassing network controls, exposing sensitive endpoints, or enabling unauthorized access. This increases the risk of data leaks and broader attack surfaces.

