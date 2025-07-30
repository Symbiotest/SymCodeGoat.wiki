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

Network Policy is disabled on this Google Kubernetes Engine (GKE) cluster, which means traffic between pods is not restricted. This allows any pod to communicate with any other pod in the cluster, regardless of their intended roles or security boundaries.

## Impact

Without network policies, attackers who compromise one pod could move laterally to other pods, potentially accessing sensitive data or critical services. This increases the risk of unauthorized access, data breaches, and escalation of attacks within your Kubernetes environment.

