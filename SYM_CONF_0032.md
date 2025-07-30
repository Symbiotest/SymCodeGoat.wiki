# Use of GET Request Method With Sensitive Query Strings

| Property |  |
|:-----------|-------|
| Language | ![yaml](https://img.shields.io/badge/YAML-CB171E?logo=yaml&logoColor=fff) |
| Severity | ![medium](https://img.shields.io/badge/Medium-yellow) |
| CWE | [CWE-598: Use of GET Request Method With Sensitive Query Strings](https://cwe.mitre.org/data/definitions/598.html) |
| OWASP | A04:2021 Insecure Design |
| Confidence Level | Low |
| Impact Level | High |
| Likelihood Level | Medium |

## Description

The API key is being sent in the URL as a query parameter, which exposes it in browser history, server logs, and network monitoring tools. API keys should be transmitted in HTTP headers or the request body to keep them confidential.

## Impact

If an attacker gains access to server logs, browser history, or intercepts network traffic, they could steal the API key and use it to access or manipulate protected resources, potentially leading to data breaches, unauthorized operations, or service abuse.

