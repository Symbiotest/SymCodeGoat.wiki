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

Integrity Monitoring is disabled for Shielded GKE nodes in your Google Kubernetes Engine (GKE) cluster configuration. This means the system won't detect or alert on unauthorized changes to node boot or runtime state, reducing protection against tampering.

## Impact

If an attacker compromises a node, malicious changes could go undetected, making it harder to spot or respond to security breaches. This weakens the cluster's defenses and may allow attackers to maintain persistence or escalate privileges without detection.

