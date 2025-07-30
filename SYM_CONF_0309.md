# Improper Privilege Management

| Property |  |
|:-----------|-------|
| Language | ![dockerfile](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=fff) |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | [CWE-269: Improper Privilege Management](https://cwe.mitre.org/data/definitions/269.html) |
| OWASP | A04:2021 - Insecure Design |
| Confidence Level | Medium |
| Impact Level | Medium |
| Likelihood Level | Low |

## Description

If you don't specify a non-root USER in your Dockerfile, applications inside the container will run as root by default. This gives processes inside the container unnecessary administrative privileges.

## Impact

If an attacker exploits a vulnerability in your application, running as root allows them to take full control of the container, potentially leading to data theft, container escape, or damage to the host system. Running as a non-root user limits what an attacker can do if the container is compromised.

