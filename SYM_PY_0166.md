# Use of Obsolete Function

| Property |  |
|:-----------|-------|
| Language | python |
| Severity | ![low](https://img.shields.io/badge/Low-informational) |
| CWE | CWE-477: Use of Obsolete Function |
| Confidence Level | medium |
| Impact Level | low |
| Likelihood Level | low |

## Description

The code uses the deprecated 'MONGODB-CR' authentication mechanism when connecting to MongoDB with pymongo. This method has been removed in MongoDB 4.0 and above, making connections unreliable or impossible with newer servers.

## Impact

Relying on an obsolete authentication method can prevent your application from connecting to modern MongoDB deployments, potentially causing outages. If older, unsupported auth methods are used, it may also expose your system to security risks that have been fixed in newer authentication protocols.

