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

Integrity monitoring is disabled for Shielded GKE node pools, which means the nodes are not being checked for unauthorized changes or tampering. This weakens the security of the Kubernetes cluster.

## Impact

If integrity monitoring is off, attackers could compromise or alter node configurations without detection, potentially leading to unauthorized access, data breaches, or persistence of malicious activity within your GKE cluster.

