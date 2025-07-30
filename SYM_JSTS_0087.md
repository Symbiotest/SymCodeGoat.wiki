# Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection')

| Property |  |
|:-----------|-------|
| Language | javascript |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | CWE-78: Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') |
| OWASP | A01:2017 - Injection |
| Confidence Level | low |
| Impact Level | high |
| Likelihood Level | low |

## Description

Using user-controlled input as a command in child_process functions (like exec or spawn) can allow attackers to inject malicious commands. This happens when input isn't properly validated or sanitized before being passed to the system shell.

## Impact

If exploited, an attacker could execute arbitrary system commands on your server, potentially leading to data theft, data loss, system compromise, or service disruption. This could grant unauthorized access, escalate privileges, or allow full control over the affected system.

