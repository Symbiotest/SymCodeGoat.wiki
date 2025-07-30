# Improper Access Control

| Property |  |
|:-----------|-------|
| Language | hcl |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-284: Improper Access Control |
| OWASP | A05:2017 - Broken Access Control |
| Confidence Level | low |
| Impact Level | low |
| Likelihood Level | low |

## Description

The Azure Function App is deployed without authentication enabled, allowing anyone to access its endpoints without verifying their identity. This leaves your application open to unauthorized access.

## Impact

Without authentication, attackers or unauthorized users could invoke your function app's APIs, potentially exposing sensitive data, triggering unintended operations, or increasing the risk of abuse. This lack of access control can lead to data leaks, service misuse, or security breaches.

