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

The Azure Data Factory resource is not configured to use a Git repository for source control. This means changes to data factory pipelines and resources are not tracked or versioned.

## Impact

Without source control, unauthorized or accidental changes can go undetected, increasing the risk of misconfigurations or data leaks. Attackers or insiders could alter pipelines without an audit trail, making it harder to recover or investigate incidents.

