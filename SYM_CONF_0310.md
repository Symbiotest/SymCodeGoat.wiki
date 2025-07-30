# Missing Authorization

| Property |  |
|:-----------|-------|
| Language | dockerfile |
| Severity | ![high](https://img.shields.io/badge/High-important) |
| CWE | CWE-862: Missing Authorization |
| Confidence Level | high |
| Impact Level | high |
| Likelihood Level | medium |

## Description

Mounting the Docker socket (docker.sock) inside a container gives processes in the container full control over the Docker host. This exposes the host to risks if the container is compromised.

## Impact

If an attacker gains access to the container, they can use the Docker socket to escape the container and execute arbitrary commands on the host system, potentially leading to full system compromise, data breaches, or lateral movement across your infrastructure.

