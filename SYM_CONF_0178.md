# Improper Access Control

| Property |  |
|:-----------|-------|
| Language | ![hcl](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=fff) |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | [CWE-284: Improper Access Control](https://cwe.mitre.org/data/definitions/284.html) |
| OWASP | A05:2017 - Broken Access Control |
| Confidence Level | Low |
| Impact Level | Low |
| Likelihood Level | Low |

## Description

The firewall rule allows incoming RDP (TCP port 3389) connections from any IP address, exposing remote desktop access to the public internet. This unrestricted access makes the server vulnerable to unauthorized login attempts and attacks.

## Impact

If exploited, attackers could attempt to gain remote control of your virtual machines via RDP, leading to possible data breaches, resource misuse, or full environment compromise. Exposing RDP to the internet significantly increases the risk of brute-force attacks and unauthorized access.

